Written by ai-grid-provider-backend in git write mode: one file per subscription, `<id>.yaml`.
This file keeps the directory in git when no subscriptions exist.

## Lab: rh-ai kubeadmin visibility

The MaaS portal (OpenShift OAuth / kubeadmin) matches unprefixed `system:cluster-admins`.
OSAC create stamps only org-qualified groups, so lab subscriptions must also list:

```yaml
owner:
  groups:
  - name: <org-uuid>/<group>
  - name: system:cluster-admins
```

(and the same under `MaaSAuthPolicy.spec.subjects.groups`).

Argo app `acm-models-catalog-subscriptions-sno-02` self-heals from this directory — live `oc patch` alone will not stick.
If provider-backend rewrites a file and drops `system:cluster-admins`, re-add it (or teach the backend) before expecting kubeadmin to see that subscription.
