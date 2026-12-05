### Taewook Yeo (Teddy)

Security engineer building **[AEGI](https://github.com/AEGI-Inc/aegi-framework)**: it finds the data-access paths that no single SaaS console shows, across SaaS apps, automations and AI agents.

**What AEGI does today**

- Pulls identities, permissions and audit logs from 10 SaaS (Okta, Google Workspace, Microsoft 365, Slack, GitHub, Salesforce, Atlassian, Snowflake, GCP, AWS) into one access graph.
- Flags *Access Gaps* (access granted through an integration or automation, not through a role anyone reviewed), cross-SaaS threats, and ISMS-P / PIPA / ISO 27001 control failures.
- An AI investigator answers analyst questions with tool calls over the graph and Splunk logs. The graph does the computing; the model only calls tools and explains. Internal eval: 22/23 log-investigation questions.
- Live at [dash.aegi.site](https://dash.aegi.site), public demo at [demo.aegi.site](https://demo.aegi.site). A design partner runs the on-prem build on its own tenants.

**Open source**

- CNCF [Cartography](https://github.com/cartography-cncf/cartography): 4 PRs in review, [#3692](https://github.com/cartography-cncf/cartography/pull/3692) Okta tenant values, [#3693](https://github.com/cartography-cncf/cartography/pull/3693) Okta SSO app-to-tenant links, [#3694](https://github.com/cartography-cncf/cartography/pull/3694) Jira Automation rules, [#3695](https://github.com/cartography-cncf/cartography/pull/3695) Google Workspace Apps Script ([tracking issue #3691](https://github.com/cartography-cncf/cartography/issues/3691)).
- [AEGI-Inc/aegi-framework](https://github.com/AEGI-Inc/aegi-framework): cross-SaaS object/relation model, verification rules and local runtime.

**Also**

- Paper accepted at KSII ICONI 2026 (co-first author): *No SaaS Is an Island: A Graph Framework for Managing Cross-SaaS Connections*. Patent filed (2026.11).
- Korea University, Smart Security (Privacy minor) · BoB (Best of the Best) 15th · Privacy team intern at Toss Securities (2024).

---

### 여태욱 (Taewook Yeo)

고려대학교 스마트보안학부(개인정보보호 융합전공) 재학 중이며, BoB 15기 기업보안 트랙에서 활동하고 있습니다.

규제나 인증 기준을 문서에만 두지 않고, 실제 시스템 데이터를 바탕으로 자동으로 점검·통제하는 방법에 관심이 많습니다. 요즘은 AI 에이전트나 여러 SaaS가 서로 연동되면서 생기는 권한 사각지대를 어떻게 파악하고 줄일 수 있을지 고민하며 직접 만들어 보고 있습니다.

---

#### 최근 하고 있는 일

- **[AEGI](https://github.com/AEGI-Inc/aegi-framework) (BoB 15기 팀 프로젝트)**  
  Okta, Google Workspace, Slack, GitHub, Salesforce, Atlassian 등 10개 SaaS의 계정·앱·권한을 하나의 그래프로 묶어 분석하는 플랫폼을 만들고 있습니다. ISMS-P·ISO 27001·개인정보보호법 자동 진단과 SaaS·에이전트 연동 기반 과다 권한(Access Gap) 탐지를 맡았습니다.  
  - KSII ICONI 2026 논문 게재 승인 (공동 1저자) · *No SaaS Is an Island: A Graph Framework for Managing Cross-SaaS Connections*  
  - 특허 출원 (2026.11, 공동 발명)
- **CNCF Cartography 오픈소스 기여 (진행 중)**  
  Okta SDK에서 대상 SaaS 테넌트 값이 누락되는 문제를 실측해 수정하고, Okta SSO 연결·Jira Automation·Google Apps Script 수집 기능을 PR 4건([#3692](https://github.com/cartography-cncf/cartography/pull/3692)–[#3695](https://github.com/cartography-cncf/cartography/pull/3695), 추적 이슈 [#3691](https://github.com/cartography-cncf/cartography/issues/3691))으로 올려 리뷰를 진행 중입니다.
- **토스증권 개인정보보호팀 인턴 (2024.01 – 2024.02)**  
  사내 BI·업무 대시보드를 전수 순회하며 계좌·주민등록번호 등 9종 개인정보 노출을 자동 탐지하는 도구를 구현했습니다.

---

#### 주요 저장소

- [cartography (fork)](https://github.com/teddyyeo/cartography) — CNCF Cartography Cross-SaaS 연결·자동화 수집 기여 브랜치
- [RSA-lattice-attack](https://github.com/teddyyeo/RSA-lattice-attack) — 일부 비트가 노출된 1024-bit RSA 소인수 복구 (Herrmann–May 격자 공격, 2026 암호분석경진대회)
- [malware-classification](https://github.com/teddyyeo/malware-classification) — PE 정적 특징 기반 악성코드 7종 분류 (LightGBM)
- [AdvancedEncryptionStandard_C](https://github.com/teddyyeo/AdvancedEncryptionStandard_C) — C로 직접 구현한 NIST AES
- [minishell](https://github.com/teddyyeo/minishell) — 42서울 C 셸 구현 (파이프·리다이렉션·시그널)

---

#### 관심 분야

- 개인정보보호법 · 정보보호 관리체계(ISMS-P, ISO 27001) · 정량적 위험관리
- Cross-SaaS 및 AI 에이전트 위임 권한 통제
- Python · C · Bash 기반 보안 점검 자동화

Contact: haribozyme@korea.ac.kr
