# Security Notice

This repository must not contain real passwords, private keys, SIP credentials, ESL credentials, customer recordings, CDR exports, or production database dumps.

Before using the commands in the guide:

1. Replace every placeholder and every `CHANGE_ME` value.
2. Create a new `.env` per deployment and keep it out of Git.
3. Review all IP addresses, Docker subnets, SIP trust networks, and firewall rules for the target environment.
4. Rotate credentials that were used during lab development before production use.
5. Restrict FusionPBX Web administration and FreeSWITCH ESL access to trusted networks.
6. Do not expose all FreeSWITCH SIP/WebSocket listeners to the Internet by default; use Kamailio as the deliberate SIP edge unless the design says otherwise.
7. Treat recordings, voicemail, CDR, logs, and backups as sensitive customer data.
8. Use HTTPS for the Web UI and evaluate SIP TLS/SRTP where required.
9. Use a private repository when configuration contains internal hostnames, IP plans, or customer infrastructure details.

The current lab configuration is documented for reproducibility and learning. It is not, by itself, a production security baseline.
