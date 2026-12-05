## Taewook Yeo (Teddy)

Security engineer working on cross-SaaS and AI-agent access control. I turn compliance rules into checks that run on real system data, and I build the tools that do it.

[LinkedIn](https://www.linkedin.com/in/taewook-yeo-0b43402b6) · haribozyme@korea.ac.kr · Seoul, Korea

---

### Now: AEGI (BoB 15th team project, 2026.07 – present)

**[AEGI](https://github.com/AEGI-Inc/aegi-framework)** finds the data-access paths that no single SaaS console shows, across SaaS apps, automations and AI agents. I lead most of the engineering across the three team repos.

- **Access graph**: pulls identities, permissions and audit logs from 10 SaaS (Okta, Google Workspace, Microsoft 365, Slack, GitHub, Salesforce, Atlassian, Snowflake, GCP, AWS) into one graph.
- **Access Gaps and threats**: flags access granted through an integration or automation rather than a reviewed role, plus cross-SaaS threat scenarios.
- **Compliance diagnosis**: checks ISMS-P, ISO 27001 and Korea's PIPA against actual SaaS settings and permissions, with four outcomes (met, not met, manual check, cannot judge) so uncollected checks never count as passing. Each failure links to remediation steps.
- **AI investigator**: answers analyst questions with tool calls over the graph and Splunk logs. The graph does the computing; the model calls tools and explains. Internal eval: 22/23 log-investigation questions.
- **Shipped**: live at [dash.aegi.site](https://dash.aegi.site), public demo at [demo.aegi.site](https://demo.aegi.site), on-prem build running at a design partner.
- **Output**: paper accepted at KSII ICONI 2026 (co-first author), *No SaaS Is an Island: A Graph Framework for Managing Cross-SaaS Connections*; patent filed (2026.11).

### Open source

- **CNCF [Cartography](https://github.com/cartography-cncf/cartography)**: 4 PRs in review ([tracking issue #3691](https://github.com/cartography-cncf/cartography/issues/3691))
  - [#3692](https://github.com/cartography-cncf/cartography/pull/3692) keep Okta target-tenant values from `settings.app`
  - [#3693](https://github.com/cartography-cncf/cartography/pull/3693) link Okta SSO apps to the tenants they sign users into
  - [#3694](https://github.com/cartography-cncf/cartography/pull/3694) ingest Jira Automation rules
  - [#3695](https://github.com/cartography-cncf/cartography/pull/3695) ingest standalone Google Workspace Apps Script projects
- **[AEGI-Inc/aegi-framework](https://github.com/AEGI-Inc/aegi-framework)**: cross-SaaS object/relation model, verification rules and local runtime.

### Experience

**Toss Securities**, Privacy team intern (2024.01 – 2024.02)
- Built a scanner that crawls every internal BI dashboard and detects 9 types of personal data (account, resident ID, passport and driver's license numbers, phone, email, address, IP). Unreachable screens are logged separately so "not checked" never passes as "clean".
- Mapped internal policies to ISMS-P, ISO 27001/27017 and regulator self-assessment items.

### Education and training

- **Korea University**, Smart Security, Privacy minor (2021 – 2027.02). GPA 4.1/4.5, Dean's List 5 semesters.
- **BoB (Best of the Best) 15th**, Enterprise Security track (2026.07 – 2027.03)
- **Financial Security Institute Academy**: malware unpacking, memory forensics, incident response (2023)
- **42 Seoul**: C and Bash systems programming, Linux hardening (2022 – 2023)

### Awards

- Chief of Naval Operations Award, Navy Startup Competition (2025), MiliMeter: data pipeline and AI structuring
- Special Prize, FSI FIESTA cyber threat analysis competition (2022)
- Silver Medal, British Mathematical Olympiad (2017)

### Selected repositories

- [RSA-lattice-attack](https://github.com/teddyyeo/RSA-lattice-attack): factor 1024-bit RSA with partially leaked bits (Herrmann–May lattice attack, 2026 Korean cryptanalysis contest)
- [malware-classification](https://github.com/teddyyeo/malware-classification): 7-family malware classification from static PE features (LightGBM)
- [AdvancedEncryptionStandard_C](https://github.com/teddyyeo/AdvancedEncryptionStandard_C): NIST AES from scratch in C
- [minishell](https://github.com/teddyyeo/minishell): Unix shell in C with pipes, redirection and signals

### Skills

- **Security and compliance**: ISMS-P, ISO 27001:2022, PIPA, SaaS identity (SSO, OAuth, SCIM), Splunk SPL
- **Engineering**: TypeScript, Python, C, Bash, Cloudflare Workers and D1
- **AI**: LLM tool calling, eval sets with ground truth, cited retrieval, running coding agents in parallel
- **Languages**: English (TOEIC 990, OPIc AL), Korean (native)
