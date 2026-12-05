## Taewook Yeo (Teddy)

Security engineer working on cross-SaaS and AI-agent access control. I turn compliance rules into checks that run on real system data, and I build the tools that do it.

Korea University (Smart Security) · BoB 15th · [LinkedIn](https://www.linkedin.com/in/taewook-yeo-0b43402b6) · haribozyme@korea.ac.kr

---

### AEGI: cross-SaaS access graph (2026 – present)

**[AEGI](https://github.com/AEGI-Inc/aegi-framework)** finds the data-access paths that no single SaaS console shows, across SaaS apps, automations and AI agents. I lead most of the engineering across the three team repos.

- **Access graph**: pulls identities, permissions and audit logs from 10 SaaS (Okta, Google Workspace, Microsoft 365, Slack, GitHub, Salesforce, Atlassian, Snowflake, GCP, AWS) into one graph.
- **Access Gaps and threats**: flags access granted through an integration or automation rather than a reviewed role, plus cross-SaaS threat scenarios.
- **Compliance diagnosis**: checks ISMS-P, ISO 27001 and Korea's PIPA against actual SaaS settings and permissions, with four outcomes (met, not met, manual check, cannot judge) so uncollected checks never count as passing. Each failure links to remediation steps.
- **AI investigator**: answers analyst questions with tool calls over the graph and Splunk logs. The graph does the computing; the model calls tools and explains. Internal eval: 22/23 log-investigation questions.
- **Shipped**: live at [dash.aegi.site](https://dash.aegi.site), public demo at [demo.aegi.site](https://demo.aegi.site), on-prem build running at a design partner.
- **Stack**: TypeScript, Cloudflare Workers and D1, Splunk, React.

### Open source

**CNCF [Cartography](https://github.com/cartography-cncf/cartography)**: 4 PRs in review ([tracking issue #3691](https://github.com/cartography-cncf/cartography/issues/3691))
- [#3692](https://github.com/cartography-cncf/cartography/pull/3692) keep Okta target-tenant values from `settings.app`
- [#3693](https://github.com/cartography-cncf/cartography/pull/3693) link Okta SSO apps to the tenants they sign users into
- [#3694](https://github.com/cartography-cncf/cartography/pull/3694) ingest Jira Automation rules
- [#3695](https://github.com/cartography-cncf/cartography/pull/3695) ingest standalone Google Workspace Apps Script projects

**[AEGI-Inc/aegi-framework](https://github.com/AEGI-Inc/aegi-framework)**: cross-SaaS object/relation model, verification rules and local runtime.

### Earlier work

- **Personal-data exposure scanner** (Toss Securities privacy team, 2024): crawls every internal BI dashboard and detects 9 types of personal data. Unreachable screens are logged separately so "not checked" never passes as "clean".
- **[RSA-lattice-attack](https://github.com/teddyyeo/RSA-lattice-attack)**: factors 1024-bit RSA from partially leaked bits (Herrmann–May lattice attack).
- **[malware-classification](https://github.com/teddyyeo/malware-classification)**: 7-family malware classification from static PE features (LightGBM).
- **[AdvancedEncryptionStandard_C](https://github.com/teddyyeo/AdvancedEncryptionStandard_C)**: NIST AES from scratch in C.
- **[minishell](https://github.com/teddyyeo/minishell)**: Unix shell in C with pipes, redirection and signals.

### Writing

- *No SaaS Is an Island: A Graph Framework for Managing Cross-SaaS Connections*, KSII ICONI 2026 (accepted, co-first author)
