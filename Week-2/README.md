# Week 2: MinIO Local Setup & Network Diagnostics
## Overview
Local MinIO object storage setup and network diagnostic validation to verify reachability, port exposure, HTTP response headers, and routing behavior.
## Environment Context
- **Repository Structure**: Organized under `week-2/` within the portfolio repository (`my-project`).
- **Local Gateway**: `192.168.8.1`
- **Target Service**: Local MinIO instance
## Diagnostic Findings
1. **Reachability (`ping`)**: Verified baseline ICMP connectivity to the local network/gateway.
2. **Port & Socket Inspection (`netstat`)**: Confirmed listening/active sockets for the local service.
3. **HTTP Header Analysis (`curl`)**: Inspected HTTP headers returned by the MinIO endpoint to verify service responsiveness without exposing sensitive payloads.
4. **Route Tracing (`tracert`)**: Traced path hops toward the destination; intermediate `*` hops reflect standard ICMP filtering/rate-limiting rather than a broken endpoint.
## Security Notes
- Do **not** commit real MinIO root passwords, access keys, secret keys, or tokens to `README.md` or any tracked file.
- Keep documentation focused on sanitized identifiers, ports, and diagnostic observations.
- Review diffs before committing to ensure no local environment secrets or unintended files are included.
