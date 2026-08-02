# OVN-Kubernetes Local Gateway Mode Health Check Fix

Workaround for Submariner health check failures when using OVN-Kubernetes in local gateway mode.
This workaround is relevant only for ** NON-GlobalNet ** Submariner deployments.

## Problem

**Issue:** [submariner-io/submariner#3857](https://github.com/submariner-io/submariner/issues/3857)

Gateway status shows `error: "Failed to successfully ping the remote endpoint IP"` even though the IPsec tunnel is up.

**Root Cause:** OVN's pod-subnet masquerade rule changes the source IP of Submariner health check packets, causing remote health checks to fail.

**Solution:** DaemonSet that adds a higher-priority SNAT-to-self rule, preventing OVN from masquerading health check traffic

## Deployment

Apply on **both clusters**:

```bash
# Apply the workaround
kubectl apply -f https://raw.githubusercontent.com/yboaron/submariner-workarounds/main/ovn-local-gateway-health-check/submariner-ovn-snat-workaround.yaml

# Verify DaemonSet is running
kubectl get ds -n submariner-operator submariner-ovn-snat-fix

# Check Submariner status (wait ~30 seconds)
kubectl get gateway -A
```

Expected gateway status: **connected**

## Cleanup

To remove the workaround on **both clusters**:

```bash
# Delete DaemonSet
kubectl delete -f https://raw.githubusercontent.com/yboaron/submariner-workarounds/main/ovn-local-gateway-health-check/submariner-ovn-snat-workaround.yaml

# Run cleanup Job (removes nftables rules + flushes conntrack)
kubectl apply -f https://raw.githubusercontent.com/yboaron/submariner-workarounds/main/ovn-local-gateway-health-check/submariner-ovn-snat-cleanup.yaml

# Wait for completion
kubectl wait --for=condition=complete job/submariner-ovn-snat-cleanup \
  -n submariner-operator --timeout=60s

# Delete cleanup Job
kubectl delete -f https://raw.githubusercontent.com/yboaron/submariner-workarounds/main/ovn-local-gateway-health-check/submariner-ovn-snat-cleanup.yaml
```

Gateway status should change back to **error** after cleanup.

## How It Works

Adds a higher-priority nftables rule (priority 50) that performs SNAT-to-self. Linux conntrack allows SNAT only once per connection, so the first SNAT (to same IP) prevents OVN's masquerade rule (priority 101) from applying.

**Priority order:**
```
 -110: SUBMARINER-POSTROUTING
   50: SUBMARINER-HEALTHCHECK-SNAT ← workaround (SNAT-to-self)
  100: mgmtport-snat
  101: ovn-kube-local-gw-masq (blocked by conntrack)
```

## Files

- [`submariner-ovn-snat-workaround.yaml`](https://github.com/yboaron/submariner-workarounds/blob/main/ovn-local-gateway-health-check/submariner-ovn-snat-workaround.yaml) - DaemonSet that applies the fix
- [`submariner-ovn-snat-cleanup.yaml`](https://github.com/yboaron/submariner-workarounds/blob/main/ovn-local-gateway-health-check/submariner-ovn-snat-cleanup.yaml) - Job that removes the fix

## Troubleshooting

Check pod logs if DaemonSet fails:
```bash
kubectl logs -n submariner-operator -l app=submariner-ovn-snat-fix
```

## References

- Issue: https://github.com/submariner-io/submariner/issues/3857
- Submariner Slack: #submariner on Kubernetes Slack
