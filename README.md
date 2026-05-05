# Submariner Workarounds

Community-contributed workarounds for known Submariner issues.

## Available Workarounds

### [OVN-Kubernetes Local Gateway Mode Health Check Fix](ovn-local-gateway-health-check/)

**Issue:** [submariner-io/submariner#3857](https://github.com/submariner-io/submariner/issues/3857)  
**Affects:** Submariner with OVN-Kubernetes in local gateway mode  
**Symptoms:** Gateway status shows "error" with message "Failed to successfully ping the remote endpoint IP"  
**Root Cause:** OVN's pod-subnet masquerade rule breaks Submariner health checks  
**Solution:** DaemonSet that applies SNAT-to-self rule to prevent OVN masquerade  

**Quick Start:**
```bash
kubectl apply -f ovn-local-gateway-health-check/submariner-ovn-snat-workaround.yaml
```

See [detailed documentation](ovn-local-gateway-health-check/README.md) for full instructions.

---

## How to Use This Repository

Each workaround has its own directory with:
- **README.md** - Detailed problem description, deployment, and cleanup instructions
- **YAML manifests** - Kubernetes resources to deploy the workaround
- **Scripts** (optional) - Helper scripts for testing or automation

## Prerequisites

- Working Submariner installation
- `kubectl` access to affected clusters
- Cluster admin permissions

## Contributing

Found a workaround that helps? Contributions welcome!

Please ensure submissions include:
- Clear issue reference (GitHub issue number)
- Problem description and root cause
- Deployment instructions
- Verification steps
- Cleanup/removal procedure
- Testing on real clusters

## Disclaimer

These are community workarounds for known issues, not official solutions from the Submariner project. They are intended as temporary fixes until proper upstream solutions are available.

**Important:**
- Test thoroughly in non-production environments first
- Monitor for upstream fixes that make workarounds obsolete
- Use at your own risk

## License

Apache 2.0 (same as Submariner project)

## Maintainer

Yossi Boaron ([@yboaron](https://github.com/yboaron))
