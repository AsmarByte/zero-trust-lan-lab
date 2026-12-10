# Zero-Trust-Inspired LAN Segmentation Lab

A Cisco Packet Tracer lab exploring role-based network segmentation, least-privilege access paths, switch-port controls, and centralized visibility for a small enterprise LAN.

The title is intentionally “zero-trust-inspired”: VLANs and ACLs are useful enforcement controls, but a complete Zero Trust Architecture also requires strong identity, device posture, continuous policy decisions, telemetry, and governance beyond what Packet Tracer models here.

## Lab design

- Two Cisco Catalyst 3560 multilayer switches
- Ten endpoint devices divided across four business roles
- Dedicated VLANs for Management, HR, Employees, and Administration
- Inter-VLAN routing with explicit access-control lists
- Switch port security with a single learned MAC address and shutdown on violation
- Central controller view for topology and policy inspection

## Security objectives

1. Prevent unnecessary lateral movement between user groups.
2. Permit only the business flows required by each role.
3. Reduce rogue-device risk on access ports.
4. Keep management access separate from ordinary user traffic.
5. Verify both allowed and denied paths with repeatable connectivity tests.

## Repository contents

- `ZeroTrustLAN_Project.pkt` — Packet Tracer project file

Open the `.pkt` file with a compatible Cisco Packet Tracer release. Review VLANs, trunks, switched virtual interfaces, ACL direction, and port-security state before running tests.

## Validation checklist

- Confirm every access port belongs to the intended VLAN.
- Confirm trunks carry only the required VLANs.
- Test permitted same-role and cross-role flows.
- Test prohibited lateral paths and record the ACL counter change.
- Connect an unexpected endpoint and verify the configured port-security response.
- Confirm management interfaces are unreachable from ordinary employee ports.

## Lessons learned

- Segmentation quality depends on a clear communication matrix before configuration begins.
- An ACL can be syntactically valid but ineffective when applied on the wrong interface or in the wrong direction.
- Port-security violations need an operational recovery procedure to avoid unnecessary downtime.
- Network policy should be validated with negative tests, not only successful pings.

## Limitations

This is a simulated educational network. It does not model production identity providers, endpoint detection, device certificates, network access control, or continuous risk evaluation. No public license is granted in this prepared version.
