# NIS2 → ISO 27001 → IT-Grundschutz: Mapping & Gap Check

**"We are ISO 27001 certified. What do we still need to do for NIS2?"**

NIS2 has been German law since 6 December 2025 (BSIG as amended by the NIS2UmsuCG). Many companies already run an ISO/IEC 27001 ISMS or BSI IT-Grundschutz. This workbook shows where those frameworks already cover the NIS2 duties, where gaps remain, and how ready an organisation is, area by area.

## What's inside

| Tab | Content |
|---|---|
| **Company** | Profile of Musterfirma GmbH, a fictional mid-sized manufacturer used as the example case |
| **Mapping** | 13 NIS2 duties mapped to the German BSIG, ISO/IEC 27001:2022 (clauses and Annex A) and the IT-Grundschutz-Kompendium (Edition 2023), with a coverage rating and a note on what NIS2 adds |
| **Gap Check** | 36 Yes / Partly / No / N/A questions with evidence notes |
| **Results** | Readiness score per area, calculated automatically |
| **About** | Purpose, method, sources and limits |

File: `NIS2-ISO27001-Grundschutz-Gap-Check.xlsx`

## The example case: Musterfirma GmbH (fictional)

- Makes industrial pumps and valves, Baden-Württemberg; 180 employees, €32 million turnover
- Manufacturing of machinery (NIS2 Annex II) and medium-sized → **important entity** (*wichtige Einrichtung*, § 28 BSIG)
- ISO/IEC 27001 certified since 2023; small IT team; firewall run by a managed service provider

**Result: 51 % overall NIS2 readiness.**

| Area | NIS2 | Score | Rating |
|---|---|---|---|
| Risk analysis & policies | Art. 21(2)(a) | 83 % | On track |
| Incident handling | Art. 21(2)(b) | 50 % | Gaps to close |
| Business continuity | Art. 21(2)(c) | 17 % | Major gaps |
| Supply chain | Art. 21(2)(d) | 50 % | Gaps to close |
| Secure acquisition & development | Art. 21(2)(e) | 50 % | Gaps to close |
| Effectiveness | Art. 21(2)(f) | 67 % | Gaps to close |
| Cyber hygiene & training | Art. 21(2)(g) | 50 % | Gaps to close |
| Cryptography | Art. 21(2)(h) | 50 % | Gaps to close |
| HR, access & assets | Art. 21(2)(i) | 83 % | On track |
| MFA & secure communication | Art. 21(2)(j) | 50 % | Gaps to close |
| Governance | Art. 20 | 25 % | Major gaps |
| Incident reporting | Art. 23 | 0 % | Major gaps |
| Registration & scope | Art. 3(4) | 75 % | Gaps to close |

## The mapping at a glance

| NIS2 | Measure | BSIG | ISO 27001 coverage |
|---|---|---|---|
| Art. 21(2)(a) | Risk analysis and information security policies | § 30 Abs. 2 Nr. 1 | High |
| Art. 21(2)(b) | Incident handling | § 30 Abs. 2 Nr. 2 | High |
| Art. 21(2)(c) | Business continuity, backup, disaster recovery, crisis management | § 30 Abs. 2 Nr. 3 | Medium |
| Art. 21(2)(d) | Supply chain security | § 30 Abs. 2 Nr. 4 | Medium |
| Art. 21(2)(e) | Security in acquisition, development and maintenance, incl. vulnerability handling and disclosure | § 30 Abs. 2 Nr. 5 | High |
| Art. 21(2)(f) | Assessing the effectiveness of the measures | § 30 Abs. 2 Nr. 6 | High |
| Art. 21(2)(g) | Basic cyber hygiene and cybersecurity training | § 30 Abs. 2 Nr. 7 | Medium |
| Art. 21(2)(h) | Cryptography and encryption | § 30 Abs. 2 Nr. 8 | High |
| Art. 21(2)(i) | HR security, access control and asset management | § 30 Abs. 2 Nr. 9 | High |
| Art. 21(2)(j) | MFA, secured communication, secured emergency communication | § 30 Abs. 2 Nr. 10 | Medium |
| Art. 20 | Governance: management approves, oversees and is trained | § 38 | Low |
| Art. 23 | Reporting significant incidents | § 32 Abs. 1 | Low |
| Art. 3(4) | Registration with the competent authority | § 28, § 33 | Low |

The Annex A controls and Grundschutz Bausteine for each row are in the Mapping tab.

## Key findings: what ISO 27001 does not cover by itself

1. **Incident reporting (Art. 23 / § 32 BSIG):** fixed deadlines counted from becoming aware: early warning within 24 hours, notification within 72 hours, final report one month after the notification. ISO 27001 has no reporting duty towards an authority.
2. **Management duties (Art. 20 / § 38 BSIG):** management must implement and oversee the measures, attend training regularly, and is liable for breaches. ISO leadership clauses create no personal duty for directors.
3. **Registration (§ 33 BSIG):** in-scope entities must register with the BSI within three months and report changes within two weeks.
4. **Crisis management and emergency communication (Art. 21(2)(c) and (j)):** named explicitly in NIS2. An ISMS is not a full BCMS; BSI-Standard 200-4 or ISO 22301 closes the gap.
5. **Supply chain depth (Art. 21(3)):** each direct supplier's vulnerabilities and secure development practices must be considered.

## How to use it for your own organisation

1. Read the Mapping tab against the controls and Bausteine you already run.
2. Clear the example answers in Gap Check and answer each question with evidence.
3. Results updates automatically: 80 % and above = on track, 50–79 % = gaps to close, below 50 % = major gaps.

## Sources

- Directive (EU) 2022/2555 (NIS2), Art. 3, 20, 21, 23
- BSIG as amended by the NIS2UmsuCG (BGBl. 2025 I Nr. 301), §§ 28, 30, 32, 33, 38: <https://www.gesetze-im-internet.de/bsig_2025/>
- ISO/IEC 27001:2022, clauses 4–10 and Annex A
- BSI IT-Grundschutz-Kompendium, Edition 2023; BSI-Standards 200-1 to 200-4

## Limits

An indicative mapping, not legal advice and not an official BSI or ISO cross-reference. The binding wording is the legal text. Sector-specific rules (for example Implementing Regulation (EU) 2024/2690 for digital providers, § 31 BSIG for operators of critical facilities) are not covered. Grundschutz references use Edition 2023 Baustein IDs; Grundschutz++ uses a different structure. Musterfirma GmbH is fictional; no data from a real organisation is used.

Built with AI assistance; references checked against the primary sources on 28 November 2026.

## Author

Jennifer Serrao · M.Sc. Enterprise & IT Security (Hochschule Offenburg) · ISO/IEC 27001 Lead Implementer (TÜV) · ISC2 CC
Version 1.1, November 2026
