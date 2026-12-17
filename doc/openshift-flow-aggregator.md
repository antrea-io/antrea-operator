# Flow visibility on OpenShift

Set `spec.flowAggregator` on the shared namespaced `AntreaInstall`. The
upstream and historical commercial GVK is `operator.antrea.vmware.com/v1`.
The commercial deployment bundle includes this schema. Omitting the field
preserves the existing installation's agent configuration. For example, an
Aggregate instance with a distribution-supplied image can serve both outputs.

```yaml
spec:
  flowAggregator:
    enabled: true
    mode: Aggregate
    collectorAddress: collector.monitoring.svc:4739
    enableFlowStreamService: true
    podLabels: false
```

`Aggregate` is the default mode and correlates agent observations. `Proxy`
sends individual observations. In either mode, `collectorAddress` enables
IPFIX over plaintext TCP to the specified IPv4 or DNS host and port. The
receiver must decode Antrea's enterprise information elements. In Aggregate
mode, `enableFlowStreamService` enables authenticated streaming on port
14740. Omit `collectorAddress` for streaming only. An enabled aggregator
requires at least one output. Proxy mode requires an IPFIX collector.

Both modes include Kubernetes names. The `podLabels` field controls
enrichment. The consumer may set
`FlowAggregatorImage` in `ResourceBundle.Configure`. An explicit
`spec.flowAggregator.image` takes precedence. Enablement requires an image.

## Agent, credentials and ownership

The operator enables the agent's `featureGates.FlowExporter` in the rendered
config. The managed cluster-scoped `FlowExporterDestination/operator-flow-aggregator`
references `<core namespace>/flow-aggregator:14739`, the Service DNS name
for server authentication, and CA/client credentials in that namespace.
The agent uses gRPC with mutual TLS. Its static export configuration and
any other dynamic destinations retain their values. Setting `enabled: false`
or removing the flow setting restores the requested raw agent configuration
and removes only the managed destination and its owned resources. To keep
customer-managed destinations active while the managed aggregator is disabled,
set `featureGates.FlowExporter: true` in the user agent configuration. Install
each additional aggregator in its own namespace with a separate
`FlowExporterDestination` and credentials. Use the same `ANTREA_NAMESPACE`
as the managed instance so both resolve the controller's cluster identity.

The OpenShift namespace is selected once at startup by U03. Use
`flow.OwnedResources(namespace)` from
`antrea.io/antrea-operator/controllers/flow` when building the custom
`ResourceBundle.OwnedResources`. The binary embeds the flow templates.
Include the matching `flowexporterdestinations.crd.antrea.io` CRD
and `antrea-cluster-identity-reader` ClusterRole in the generated core
bundle. The standalone OpenShift renderer supplies the baseline CRD if
absent and preserves an existing schema. The shared CRD remains installed when the aggregator is disabled,
including any user-created destinations. The operator retains its core field
manager. Core and flow markers, live resource version, controller UID and
an atomic create protect occupied identities on enable. Cleanup of retired
flow objects requires the declared identity, both live ownership labels and
the current Network controller UID.
Deletes carry the observed UID and resource version.

| Scope | Managed identities while enabled |
| --- | --- |
| Core namespace | ServiceAccount, Service and Deployment `flow-aggregator`. ConfigMaps `flow-aggregator-config` and `flow-aggregator-ca`. Secrets `flow-aggregator-ca-tls` and `flow-aggregator-client-tls`. Roles and RoleBindings `flow-aggregator-certificates` and `flow-aggregator-agent`. RoleBinding `flow-aggregator-cluster-identity`. |
| kube-system | RoleBinding `flow-aggregator-authentication-reader` to the existing API server authentication reader. |
| Cluster | ClusterRoles and ClusterRoleBindings `flow-aggregator` and `flow-aggregator-agent`. ClusterRoleBinding `flow-aggregator-auth-delegator`. FlowExporterDestination `operator-flow-aggregator`. |
| Cluster, streaming enabled | ClusterRoles `antrea-operator-flow-viewer` and `antrea-operator-flow-identity-viewer`. ClusterRoleBinding `flow-aggregator-flow-viewer` for the managed Pod's ServiceAccount. |

Bind `antrea-operator-flow-viewer` in a namespace for namespace-scoped flow
access or cluster-wide for cluster-wide access. The viewer roles also
aggregate into the built-in `admin` and `view` roles, respectively. The
managed roles are specific to the operator and are retired with its streaming
configuration. A separately managed streaming aggregator can install and
use the upstream chart's viewer roles.

The operator creates credential objects with owner metadata and no data.
The provider writes the CA ConfigMap and the two Secret key pairs under
`tls.crt` and `tls.key`, preserving object metadata. It watches and updates
those named objects. Its Role omits create privileges. The agent can read the
client key and CA certificate. Reconciliation preserves certificate data
during rollout. The receiver is externally managed. For N01, hand over or
remove an older writer and resolve same-name resources before enabling. A
pre-existing unmarked credential is a collision. The selected namespace and
the ClusterOperator inventory alone cannot authorize its takeover.

## Rollout and status

Changing mode, outputs, labels or receiver changes the aggregator Pod template. One
replica uses a Recreate strategy so Aggregate mode has a single active
correlator. The config is mounted at
`/etc/flow-aggregator/flow-aggregator.conf`. For IPFIX-only profiles, a TCP
readiness probe checks the agent gRPC listener on 14739. With streaming
enabled, the Pod's HTTPS `/readyz` and `/livez` checks include stream health,
and the Service advertises `observability.antrea.io/flow-stream-service=true`
for `antctl observe` discovery. The Deployment uses the image entry point,
stderr logging, the assigned non-root UID, and a writable emptyDir at
`/var/run/antrea/apiserver` for the loopback token. A Pod loss triggers
Deployment replacement. The install reconciler also repairs missing
dedicated resources on its periodic reconciliation.

Core config changes roll the agent and controller under the U03/M01
revision contract. A change limited to aggregator configuration rolls the
aggregator. Changes to the agent gate may also activate existing independent
dynamic destinations. `AntreaInstall.status.conditions` includes
`FlowAggregatorAvailable`, with the reconciled install generation in the
message. Compare `status.coreAppliedGeneration` with the install generation.
`False/Progressing` observes rollout or termination,
`True/Available` requires the agent DaemonSet and one updated available
aggregator, and `False/Disabled` follows managed cleanup and agent
convergence. Invalid configuration, resource collisions and failed writes
surface in the core Degraded condition. Check the generation and core
Degraded condition together. Core readiness and the listener probe can be
healthy while an external receiver is unreachable.

## Qualification handoffs

- **A11 and A22.** Supply the immutable 2.8 Linux amd64 UBI image and
  exercise the entry point, restricted SCC, writable loopback token,
  provider certificate updates, listener, SAN and receiver on OpenShift.
  Verify the agent supports the dynamic destination CRD and the 2.8
  aggregator reads the controller's cluster identity using the rendered
  `ANTREA_NAMESPACE`. The identity ConfigMap belongs to the controller.
- **A23 and A19.** Use an independently queryable Antrea-aware IPFIX TCP
  collector in both modes. Verify streaming on its own and alongside IPFIX,
  and exercise a customer-managed Proxy instance while the managed
  Aggregate instance streams. Compare
  `clusterId` with the controller-allocated identity. For Proxy, baseline
  agents derive the original observation domain using FNV-1 (32 bit) over
  the node name. The original exporter address is the observed gRPC peer
  IPv4 address. Capture actual node, routing and NAT evidence for this
  mapping. For Aggregate, check the correlated timestamps and counters
  from both nodes. Default dynamic active/idle intervals here are 5s/15s.
  The 2.7 aggregate active/inactive defaults are 60s/90s. Record the
  effective agent poll interval for each run. Recreate and Pod loss can
  drop buffered records. Verify fresh flows after reconnection.
- **A18 and A21.** Freeze receiver versions and ingestion delay, image
  digests and measured scheduling/clock margins. As initial test budgets,
  allow 10 minutes for workload convergence, use a 3-minute stream for
  three aggregate active periods, and poll for 180s after close. A 180s
  initial drain and a further 180s quiet window assume a healthy receiver
  with delivery/backlog within that bound. Measure these on the candidate,
  including rollout outage. They are proposed test deadlines. No outage
  replay or production delivery latency guarantee has been measured.
- **M03 and N01.** Package the compatible CRD, exact resource declarations,
  operator RBAC and image default. Verify the effective permissions for
  binding the built-in authentication roles. Confirm ownership handover,
  namespace selection and final inventory against a 1.11 installation.
  The operator does not own the receiver, its lifecycle, other projects,
  unrelated Secrets, controller identity ConfigMap or Service-generated
  EndpointSlices. Live record delivery and commercial archive validation
  remain release checks.

The reference implementation is Antrea 2.8's Flow Aggregator chart,
`pkg/flowaggregator`, and `test/e2e/antctlobserve_test.go`.
