# SmartFarm V3 — Security Specification

**Revision:** SEC-1.0  
**สถานะ:** Requirements baseline; controls ใน SmartFarm product path ส่วนใหญ่ยังไม่ implemented.

## Security boundaries

Threat actors include unauthorized local Wi-Fi users, Internet clients, compromised browser/session, broker account misuse, replayed/stale messages, malformed device payloads, and loss of time/network. Firmware Safety Manager is the final software gate; it does not replace hardware safety. Hardware E-stop must remain independent of software and network.

## Human authentication and authorization

ใช้ authenticated session ที่ secure/HttpOnly/SameSite policy เหมาะกับ deployment. ตรวจ authorization ต่อ farm/device/action ที่ server ทุกครั้ง. Roles: `owner`, `operator`, `viewer`; deny by default. Owner grants/revokes membership; operator sends only allow-listed commands; viewer is read-only. Critical membership/role changes require audit and re-authentication policy. Browser role claims are never authoritative.

Current project has generic Manus OAuth/session support and `users.role`/`teamRole`; `appRouter` exposes `auth.me/logout`, not SmartFarm device authorization. Do not assume current global `admin/user` roles satisfy device RBAC.

## Device identity and MQTT

Each device needs unique identity and revocable credential/certificate with least-privilege topic ACL. Validate broker TLS trust chain and hostname; no insecure fallback. Commands use target ID, command ID, bounded payload, expiry, dedup and retained-flag rejection. If MQTT library cannot expose retained flag, actuator subscription stays disabled until a reviewed adapter is selected and tested.

No wildcard command ACL for devices. Telemetry publish and command receive permissions are separate. Credential provisioning/rotation/revocation workflow is required. Broker loss cannot disable local control; no E-stop function depends on MQTT.

## Local AP/API

No open/default AP or shared factory credential. AP enrollment uses owner-controlled provisioning and credentials not shown in logs. Local API requires authenticated session/token or equivalent approved mechanism, origin/CSRF control appropriate to client, rate limiting and command allow-list. Local transport is not trusted merely because it is on the farm LAN. Local stop path remains local and independent of Internet.

## Secret storage and data handling

Never place Wi-Fi/MQTT passwords, signing keys, tokens or private keys in Git, frontend bundle, telemetry, event payload, error response or logs. Backend uses runtime secret injection; never bake secrets into images. Device configuration must be protected by an approved storage/provisioning strategy; current LittleFS JSON fields are plaintext-compatible and no flash encryption/provisioning protection is implemented. This is a release blocker for real credentials.

Redact logs; bound payload size; validate encoding/ranges; use schema allow-lists. Avoid storing unnecessary personal data. Audit log records actor/action/result without secrets.

## Time, replay and updates

AUTO and expiring remote irrigation commands require valid/fresh time. Invalid time fails closed. Device firmware/config update path must verify artifact provenance and version, prevent downgrade where supported, and retain a safe recovery procedure before field rollout. No OTA rollout is authorized by this specification.

## Threat controls and test evidence

Security tests must include unauthorized roles/device scope, CSRF/origin, brute-force/rate limits, TLS trust failure, wrong device ID, malformed/oversized payload, expired/duplicate/replayed/retained command, revoked credential, clock invalidity, log redaction, secret scanning and browser bundle inspection. Pass claims require recorded test output.

## Current gaps

No device identity/ACL/command parser, no SmartFarm API authorization, no AP control handler, no credential rotation, no secure device provisioning proof, no MQTT connection and no security integration tests. `RELAY_ACTIVE_LOW`, input flags or firmware config are not security authorization evidence. Paid security services may not be added without explicit approval.
