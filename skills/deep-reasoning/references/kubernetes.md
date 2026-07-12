# Kubernetes / kubectl playbook

Extends `devops.md` for hands-on kubectl work. Two modes with different rules: **diagnosis is read-only and aggressive; mutation is slow and reversible.**

## Diagnosis flow (read-only, run freely)

Standard triage order for "something is wrong with my pod/service":

1. **State + recent events first:**
   - `kubectl get pods -o wide` — status, restarts, node, age
   - `kubectl describe pod <POD>` — read Events at the bottom FIRST; scheduling, image pull, probe failures, and OOMKills all show here
   - `kubectl get events --sort-by=.lastTimestamp -n <NS> | tail -30`
2. **Logs, including the previous crash:**
   - `kubectl logs <POD> -c <CONTAINER>` and crucially `--previous` for CrashLoopBackOff — the current container often hasn't logged anything yet
   - Multi-container pods: always specify `-c`; check init containers too (`kubectl logs <POD> -c <INIT>`)
3. **Common statuses → likely cause:**
   - `CrashLoopBackOff` → app exits: check `--previous` logs, command/args, missing config/secret, bad liveness probe killing a slow starter
   - `ImagePullBackOff` → tag typo, private registry auth (imagePullSecrets), or arch mismatch
   - `Pending` → `describe` events: insufficient resources, unsatisfiable nodeSelector/affinity/taints, or PVC unbound
   - `OOMKilled` (in describe, Last State) → raise memory limit or fix the leak; check if limit is far below actual usage
   - Ready 0/1 but Running → readiness probe failing: hit the probe endpoint yourself via `kubectl exec` or `port-forward`
4. **Service not reachable — trace the chain, don't guess:**
   - `kubectl get endpoints <SVC>` — empty endpoints = selector doesn't match pod labels (the #1 cause) or pods not Ready
   - Selector check: `kubectl get pods -l <SELECTOR-FROM-SVC>` should return your pods
   - Port chain: Service `port` → `targetPort` → containerPort actually listened on (verify with `kubectl exec <POD> -- ss -tlnp` or wget localhost)
   - DNS: `kubectl run -it --rm dbg --image=busybox:1.36 --restart=Never -- nslookup <SVC>.<NS>.svc.cluster.local`
   - Then NetworkPolicies and Ingress, in that order
5. **Node/cluster level:** `kubectl top pods` / `kubectl top nodes` (needs metrics-server), `kubectl describe node <NODE>` for pressure conditions and allocation.

## Mutation rules (slow down here)

- **Always `--dry-run=server -o yaml` or `kubectl diff -f` before `apply`.** Read the diff.
- Know the rollback before applying: `kubectl rollout undo deployment/<D>` exists — but only if the change went through the deployment. Prefer editing manifests in git + apply over `kubectl edit` (un-audited drift).
- Never `kubectl delete` a stuck resource as the first move — understand why it's stuck (`describe`, finalizers) or the replacement will stick too.
- Watch the rollout: `kubectl rollout status deployment/<D>` and tail new pod logs before declaring success.
- `kubectl exec` into prod containers is a diagnostic last resort — anything you change in a container is unaudited and dies with the pod.
- Namespace discipline: put `-n <NS>` explicitly in every mutating command; a mutation in the wrong namespace from a stale context is a classic self-inflicted incident. Check `kubectl config current-context` before any prod mutation.

## Manifest review checklist (Phase 5 for k8s YAML)

- Requests AND limits set; limit/request ratio sane; memory limit vs actual usage headroom
- Liveness ≠ readiness: liveness restarts the pod (only for true deadlock detection, generous initialDelay/failureThreshold); readiness gates traffic (can be strict)
- `imagePullPolicy` + pinned image tags (never `:latest` in prod)
- Probes on the right port/path; startup probe for slow-boot apps
- PodDisruptionBudget exists if replicas > 1; topology spread / anti-affinity for HA
- Secrets mounted, not inlined; no secret values in env dumps or logs
- securityContext: runAsNonRoot, readOnlyRootFilesystem where possible
- Graceful shutdown: preStop hook / SIGTERM handling vs terminationGracePeriodSeconds

## Useful one-liners

- Pods in a bad state: `kubectl get pods -A | grep -vE ' (Running|Completed) '` — don't use `--field-selector=status.phase!=Running` here: CrashLoopBackOff pods have phase `Running`, so that filter hides exactly what you're hunting (and shows healthy `Succeeded` pods). Note this grep also passes over Running-but-not-Ready pods — scan the READY column (`0/1`) for those
- Recent restarts: `kubectl get pods -A --sort-by='.status.containerStatuses[0].restartCount' | tail`
- What requested the most memory on a node: `kubectl describe node <N> | grep -A15 "Allocated resources"`
- Decode a secret: `kubectl get secret <S> -o jsonpath='{.data.<KEY>}' | base64 -d`
- Live YAML minus noise: `kubectl get deploy <D> -o yaml | kubectl neat` (if plugin installed)
