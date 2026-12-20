# AI Shield: standalone security app vision

Status: proposal only. No application or integration described below has been implemented or verified by this document.

## Goal
Build an open, community-contributed, desktop-launchable security application with a private local dashboard. Cyber Director is a separate supervisor that can read security alerts, explain them, and suggest options. User approval is required before quarantine, deletion, blocking, or other system-changing actions.

## Proposed components
- Wazuh: endpoint security monitoring and alert collection; requires its management components.
- ClamAV: malware scanning, with results sent to Wazuh once configured.
- Suricata: network detection on traffic visible to its monitoring interface.
- Local model via Ollama: optional alert explanations, not a source of ground truth. The Director integration must be designed and tested.

## Initial roadmap
1. Verify memory, disk, operating system, networking, existing services and backups before deployment. Do not alter existing MARK-LIV files.
2. Design a local-only dashboard with explicit disconnected and unconfigured states; use simulated events marked as such for development.
3. Connect a read-only Wazuh source; test safely with a non-malicious event.
4. Add and validate ClamAV and Suricata integrations one at a time. Document coverage and limitations.
5. Design an authenticated, least-privilege interface for Cyber Director. Keep explanations read-only and require explicit user approval for actions.
6. Review project and dependency licenses before selecting an open-source license or distributing combined software. Add contribution and security-reporting guidelines.
7. Document installation, resource requirements, privacy, updates, recovery and removal. Test on supported systems.

## Related projects to study
- https://github.com/CarbeneAI/Specter — Wazuh/Suricata dashboard with AI analysis, per project description.
- https://github.com/n-somas/ai-security-analyst — Wazuh alerts, dashboard and optional local Ollama, per project description.
- https://github.com/Security-Onion-Solutions/securityonion — security monitoring platform with Suricata and other tools; distribution and deployment differ from a lightweight desktop app.

These are references only. Their claims, licensing, maintenance, privacy, compatibility and security have not been independently verified or endorsed here.
