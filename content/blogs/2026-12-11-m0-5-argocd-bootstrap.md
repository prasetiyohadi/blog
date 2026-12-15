---
title: "The Kubernetes view role is not read-only: bootstrapping ArgoCD for my homelab"
description: "I thought that the cluster role `view` is a fixed role. I just know that it can be expanded and it does not limit only to read only permission sets."
date: 2026-12-14T20:00:00+07:00
tags: ["k3s", "argocd", "gitops", "kubevirt", "homelab"]
draft: false
cover:
  image: "/images/2026-12-11-m0-5-argocd-bootstrap.header.png"
  alt: "Header image: the post title, a terminal where the read-only identity gets \"no\" for kubectl auth can-i and Forbidden for get secrets, and the aggregated view ClusterRole with an update grant on expand-vm-spec from KubeVirt"
  relative: false
  hiddenInSingle: true   # the card repeats the title; it stays the social preview image
---

## The surprise

I thought that the cluster role `view` is a fixed role. I just know that it can be expanded and it does not limit only to read only permission sets.

It matters to me since it is possible to create a custom cluster role that can expand the default `view` but has write access to some or all resources.

What I found in review of the first merge request: `view` is an aggregated ClusterRole. Five ClusterRoles carry the label `rbac.authorization.k8s.io/aggregate-to-view: "true"`, and a controller copies their rules into `view`. One of them gives `view` an `update` verb on `subresources.kubevirt.io/expand-vm-spec`. The merge request text had said "no write verbs", and that was wrong.

Any operator that ships such a role changes the agent's access with no change in the repo. According to Kubernetes documentation, editing `view` cannot remove a grant, because the controller rewrites it.

## Why I did this

The progress in the field of IT is so fast and where a single engineer can not hope to understand all of it. The only realistic way is to use AI agent to help focus and research the relevant topics of the industry based on the user preferences. The infrastructure IaC and GitOps is the best practices of the current IT industry, regardless of the tools being used to maintain that. Giving constraint to the AI agent to generate code using these constraints can transform the discovery and implementation done by AI agent to a learning process by the engineer. The ability to do the tasks by myself give me the practical knowledge that will not come from just reading the resulting code.

## Setup

- Kubernetes: k3s v1.36.4, single node
- ArgoCD: v3.6.4, non-HA, pinned remote manifest through Kustomize, no Ingress
- Layout: root app-of-apps, AppProject `platform`, AppProject `system`, a few child apps
- Repo: private GitLab project, branch `main`, no CI
- Footprint: about 245 MiB for the seven ArgoCD pods, read with `kubectl top` on 2026-12-11

## Steps

I installed ArgoCD by hand, once, from a folder with the pinned manifest. Execution time: around 10 minutes.

```bash
kubectl apply -k ~/homelab-bootstrap/argocd --server-side --force-conflicts
namespace/argocd serverside-applied
customresourcedefinition.apiextensions.k8s.io/applications.argoproj.io serverside-applied
customresourcedefinition.apiextensions.k8s.io/applicationsets.argoproj.io serverside-applied
customresourcedefinition.apiextensions.k8s.io/appprojects.argoproj.io serverside-applied
... (about 55 more lines, all serverside-applied)
networkpolicy.networking.k8s.io/argocd-server-network-policy serverside-applied

kubectl -n argocd rollout status deploy/argocd-server
Waiting for deployment "argocd-server" rollout to finish: 0 of 1 updated replicas are available...
deployment "argocd-server" successfully rolled out

kubectl -n argocd get pods
NAME                                               READY   STATUS    RESTARTS   AGE
argocd-application-controller-0                    1/1     Running   0          7m5s
argocd-applicationset-controller-5d5dbcd49-lmqmv   1/1     Running   0          7m5s
argocd-dex-server-6cb7b4cd5b-6grr7                 1/1     Running   0          7m5s
argocd-notifications-controller-7cf64f44cc-jvws4   1/1     Running   0          7m5s
argocd-redis-5b746b45b-42rgx                       1/1     Running   0          7m5s
argocd-repo-server-697c686bf8-kktfv                1/1     Running   0          7m5s
argocd-server-f4476b5d7-nvlsn                      1/1     Running   0          7m5s
```

I ran those flags as my runbook gave them. They are the flags upstream's own quick start uses, and I never ran the apply without `--force-conflicts`, so I do not know what it changes here.

Previously, I created the read only deploy token for ArgoCD to access the homelab GitLab repo. After the bootstrap, I passed the user and password value as a Kubernetes Secret, as the connection secret in the argocd namespace, to be used by ArgoCD to read the repo. The values go in through stdin, so they never appear in command arguments or shell history. The secret creation ran smoothly under 2 minutes.

```bash
printf 'type=git\nurl=<repo-url>\nusername=%s\npassword=%s\n' \
      "$CI_DEPLOY_USER" "$CI_DEPLOY_PASSWORD" | ssh <node> \
      'kubectl -n argocd create secret generic homelab-repo --from-env-file=/dev/stdin && kubectl -n argocd label secret homelab-repo argocd.argoproj.io/secret-type=repository'
secret/homelab-repo created
secret/homelab-repo labeled

unset CI_DEPLOY_USER CI_DEPLOY_PASSWORD
```

Then I applied root-app.yaml to create the app of apps. I ran kubectl apply at 2026-12-10 15:31:34 (+0700) and the automated sync policy created claude-readonly-rbac at 15:31:41, seven seconds later. I opened the ArgoCD web UI, and I saw the root and claude-readonly-rbac Applications appear after a while.

## What went wrong

### The `view` role is aggregated

I asked: "So the KubeVirt edited the default `view` ClusterRole?"

The decision was to keep `view` and accept the KubeVirt `update`, and revisit at the second operator or at Keycloak.

Keeping it is the right call, since managing strict permission requirements for default ClusterRole `view` and replacing permission needed by each operator using a custom role would be tedious.

Do aggregated role review after installing a new operator CRD.

### Three `create` verbs

Running `can-i --list` as the read-only identity, I saw `create` on `selfsubjectreviews`, `selfsubjectaccessreviews` and `selfsubjectrulesreviews`. I did not know exactly, but I had my suspicion that those are related to how the Kubernetes cluster client can authenticate themselves.

They come from the built-in ClusterRole `system:basic-user`, which a built-in ClusterRoleBinding gives to the group `system:authenticated`, so every authenticated identity holds them (read live on the cluster). They let an identity ask the API server about itself: who am I, can I do this, what can I do. They change no cluster state, so I let them stand and added a note to the audit step.

### No finalizer on the apps

I noticed there is no finalizer in the root-app.yaml. Deleting an app or its file leaves its resources behind per ArgoCD documentation. I leave it for now, especially in the root app of apps since it is potentially destructive if we set finalizers and the root app somehow deleted and start cascading delete to all resources under it. I will revisit it when apps hold state.

### The token that expired

The 8 hour token for the read-only kubeconfig expired and every read failed with Unauthorized. I forgot to refresh the token, and I still remember how to refresh it so I just did it.

## Result

The read-only identity checks, run on my Mac:

```bash
KUBECONFIG=$HOME/.kube/claude-ro.yaml kubectl auth whoami
ATTRIBUTE                                           VALUE
Username                                            system:serviceaccount:claude-access:claude-readonly
UID                                                 <redacted>
Groups                                              [system:serviceaccounts system:serviceaccounts:claude-access system:authenticated]
Extra: authentication.kubernetes.io/credential-id   [JTI=<redacted>]

KUBECONFIG=$HOME/.kube/claude-ro.yaml kubectl auth can-i '*' '*'
no

KUBECONFIG=$HOME/.kube/claude-ro.yaml kubectl get secrets -A
Error from server (Forbidden): secrets is forbidden: User "system:serviceaccount:claude-access:claude-readonly" cannot list resource "secrets" in API group "" at the cluster scope
```

A merge I make is applied by ArgoCD on its own. The first sync after creating the root app took 7 seconds. With a later merge, ArgoCD noticed the change about 3 minutes after the merge.

### Slower, on purpose

The new workflow is surely slower than when the AI agent do everything by itself, but the benefit of auditable and reviewable artifacts by human is what matters here since the IaC and GitOps practice make sure that every infrastructure change can be traced back to the actual owner that is accountable and not some process by AI agent. The practice also intended to enable reproducible environment in the event of disaster recovery and minimize the case where AI agent hallucination and create a slightly or very different infrastructure than actually designed.

In several merge requests so far, the review has caught a few mistakes the agent made in writing, before they merged to main branch and synced to the cluster, except the changes I did by hand and recorded outside of merged requests. The finding of aggregated `view` ClusterRole that contains KubeVirt verb shows that the permission boundary needs to be monitored regularly and whenever new operator CRDs are installed.

The GitOps practice puts disaster recovery on its design but any manual action still needs to be recorded and secrets needs to be stored somewhere outside the git commits. Knowing what is not in Git, such as the bootstrapping process and injected GitLab secret, also decides the success of disaster recovery.

## Still open

- Finalizers on the apps.
- Whether to replace `view` with one explicit role.
- Rebuilding the cluster from the repo has not been tested.

## References

Read after writing this post, for the two points above:

- [Kubernetes RBAC: Aggregated ClusterRoles](https://kubernetes.io/docs/reference/access-authn-authz/rbac/#aggregated-clusterroles)
- [Kubernetes RBAC: Restrictions on role creation or update](https://kubernetes.io/docs/reference/access-authn-authz/rbac/#restrictions-on-role-creation-or-update)
