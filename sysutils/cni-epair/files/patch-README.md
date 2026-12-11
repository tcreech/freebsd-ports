Document the lease maintenance and route verification the patches add:
the dhcp section, the state table, and the known limitations, against
the 1.3.2 text that still describes the one-shot lease.

--- README.md
+++ README.md
@@ -95,9 +95,31 @@ these hosts) rather than allocating addresses itself, found on the runtime's
 `CNI_PATH` and then in `/usr/local/libexec/cni/`. It parses JSON with `sed`
 and `grep` to avoid a `jq` dependency.
 
-With `"ipam": {"type": "dhcp"}` the plugin asks the LAN's DHCP server itself,
-from the host, before the interface moves into the jail. The result carries the
-lease's address and gateway, and its DNS server with `"leaseDns": true`.
+With `"ipam": {"type": "dhcp"}` the plugin asks the LAN's DHCP server itself.
+The jail has no `/dev/bpf` to broadcast from and no DHCP client of its own --
+and nothing inside the jail runs one either, Linux userlands included -- so the
+host leases on the container's behalf and keeps the lease alive for the
+container's lifetime: a `dhclient` runs on the epair's host-side end, identifies
+itself to the server with the container's MAC as its `dhcp-client-identifier`
+(so a reservation keyed on that MAC still resolves), and stays running after the
+initial binding to renew. A lease acquired and abandoned at `ADD` simply
+expires, and the container is left on an address the server has handed back out.
+
+The client's hook script configures the container side with `ifconfig -j` and
+`route -j`, and re-checks the default route on every lease event. Network
+state is all of the lease the host can still act on: `resolv.conf` is written
+by the runtime from the first `ADD` result and rewritten no more until
+restart, and the same design that keeps the client out of the jail (no
+`jexec`, no guest binaries) forbids editing files inside it -- so where a
+renewal comes back with different servers on a `leaseDns` network, the
+container keeps resolving against the old ones and the hook logs it. `DEL`
+stops the client; the lease itself is left to expire -- the base `dhclient`
+has no release code path at all, and none is invented here. A container that
+dies without `DEL` still cleans up, because destroying the jail destroys the
+epair and the client quits when its interface vanishes. DHCP here is
+IPv4-only; a second family needs `host-local` ranges or `CNI_ARGS` alongside.
+The result carries the lease's address and gateway, and its DNS server with
+`"leaseDns": true`.
 
 Config keys, from the plugin's own header:
 
@@ -180,6 +202,7 @@ address silently.
 | path | purpose |
 |---|---|
 | `/var/run/cni/freebsd-epair` | `<container_id>` holds `<ifname> <epair_a>` per attached interface so `DEL`/`teardown` destroys every epair cleanly |
+| `/var/run/cni/freebsd-epair/<id>.<ifname>.dhcp` | per-interface DHCP client state (pid, lease, hook script), `ipam: dhcp` only |
 | `/var/log/cni-freebsd-epair.log` | all logging; stderr is redirected here so it cannot corrupt the JSON podman parses |
 
 These keep their original `freebsd-epair` spelling even though the plugin is
@@ -304,10 +327,9 @@ why the plugin needs FreeBSD 14.0 or newer: `route -j` is not in 13.
 - `get_jail_id` falls back to progressively looser matches against `jls` output,
   the last of which greps the whole line — a container id prefix appearing in a
   path could in principle select the wrong jail.
-- A DHCP lease is taken once, at `ADD`, and never renewed or released: the
-  interface is in the jail by then, out of the host's reach, and a container
-  has no `dhclient` of its own. Give DHCP containers a reservation, or the
-  server may hand the address to something else once the lease runs out.
+- A DHCP lease is never released, only left to expire when its client is
+  stopped at `DEL`. The base `dhclient` has no release code path at all, and
+  none is invented here.
 - JSON is parsed with `sed` and `grep` to avoid a `jq` dependency, so keys are
   matched anywhere in the document rather than at a known position. This holds
   because CNI configs are small and flat.
