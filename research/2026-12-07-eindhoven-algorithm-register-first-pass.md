# What Eindhoven publishes about its own AI

*A dated first pass through the municipal algorithm register, with what it does and does not let a resident establish.*

**Status:** working note, not an accepted finding. Corrections and challenges welcome.
**Date of retrieval:** 7 December 2026. **Scope:** gemeente Eindhoven, public sources only.
**Provenance:** drafted by an AI agent; see the note at the end.

## Why this question

Eindhoven is often described as an AI region. For a resident, the more useful question is narrower: where a municipal process uses AI or an algorithm, can I find out, and can I challenge it? The municipality publishes algorithm descriptions in the national [Algoritmeregister](https://algoritmes.overheid.nl/nl/organisatie/gm0772/gemeente-eindhoven). This note asks what that publication currently shows and sets it against the municipality's own oversight documents. It is deliberately small: one municipality, one public instrument, public documents only.

## Method and limits

- Every source was retrieved and read on 7 December 2026. Links and retrieval dates are in the source list.
- Counts describe what the register displayed on that date. The register changes; a later reader may see something different.
- I did not file a Woo request, interview anyone, inspect code or assess legal compliance. Where a page says "Veld niet ingevuld" ("field not filled in"), I report that; I do not infer why.
- The full Rekenkamer report could not be retrieved: the municipal PDF aborted twice. Its findings are taken from the association's report record and from municipal documents that cite it, which is a weaker basis and is flagged in the claim table.
- Dutch titles are kept; English glosses are mine. No source text is redistributed.
- "Verified" below means *the linked public document says this*, not that the underlying claim about the world is independently confirmed.

## What the register shows

On 7 December 2026 the national register's Eindhoven page listed **12 algorithm descriptions**, all with status "In gebruik" (in use). Their "last modified" dates range from 11 March 2025 to 16 October 2026. The table reproduces the fields the page displays.

| # | Description (as published) | Category shown | Impact assessment field | Last modified |
|---|---|---|---|---|
| 1 | Online aanvragen kwijtschelding gemeentelijke belastingen | Overige algoritmes | DPIA | 2026-10-16 |
| 2 | Virtuele gemeente assistent Gem | Overige algoritmes | *not filled in* | 2026-10-16 |
| 3 | E-dienst Levensonderhoud | Impactvolle algoritmes | DPIA | 2026-10-15 |
| 4 | Inzet geautomatiseerde gezichtsvergelijking | Overige algoritmes | *not filled in* | 2026-10-12 |
| 5 | Selecteren kiesgerechtigden | Impactvolle algoritmes | DPIA | 2026-09-30 |
| 6 | eDiensten Burgerzaken | Overige algoritmes | DPIA | 2026-09-29 |
| 7 | Landelijke Aanpak Adreskwaliteit | Impactvolle algoritmes | *not filled in* | 2026-03-04 |
| 8 | Kentekencamerahandhaving Zero Emissie Zone | Impactvolle algoritmes | DPIA | 2026-01-28 |
| 9 | Sociaal Domein: PKO Kennissystemen | Impactvolle algoritmes | *not filled in* | 2025-12-17 |
| 10 | Vroegsignaleren van schulden | Impactvolle algoritmes | DPIA | 2025-11-21 |
| 11 | Parkeercontrole | Impactvolle algoritmes | DPIA | 2025-03-11 |
| 12 | Passport for Work | Impactvolle algoritmes | DPIA | 2025-03-11 |

Three observations, each checkable against the page:

**O1 — Counts.** 8 of the 12 are categorised "Impactvolle algoritmes" and 4 "Overige algoritmes". None is categorised "Hoog-risico AI-systeem" (high-risk AI system) as displayed. All 12 are in production ("In gebruik"); no pilot or announced system is visible. For scale: the register's own dashboard reported 1,688 published descriptions from 371 organisations nationally on the same day, of which 45 were labelled high-risk. Eindhoven's 12 are comparable in order of magnitude to Rotterdam (30) and Tilburg (14), below Amsterdam (72), and above Helmond (0). High-risk labels are rare across the whole register, so a low count is not by itself evidence of misclassification.

**O2 — Impact assessments.** 8 of the 12 show a DPIA in the impact-assessment field. 4 show "Veld niet ingevuld": the Gem chatbot, automated facial comparison, the national address-quality approach (LAA) and the social-domain PKO knowledge systems.

**O3 — Detail varies by entry.** The detail pages I read disclose purpose, human intervention, legal basis, data categories and supplier. For example: the welfare application entry states that a specialist can always change the algorithm's outcome and that the applicant may submit even if the algorithm says the application does not meet the rules; the debt early-warning entry states that a DPIA was carried out and that no residual risks remain; the facial-comparison entry states that processing is local and no biometric data is stored, and that the counter clerk decides whether to use the scan; the Gem chatbot entry links to its open-source code. Completeness is therefore uneven rather than absent.

## What the oversight documents add

**O4 — The municipality's own data protection officer counted more.** In an advice note dated 30 March 2026, the Functionaris Gegevensbescherming (FG) reports that when access to the internal algorithm register was granted at the end of January 2026, it contained **23 applications** — 22 in use and 1 announced. Of these, 5 had an adequate DPIA covering the algorithm, 15 had no DPIA or one that did not address the algorithm, and for 3 there was insufficient information to judge. The FG also notes that robotic process automation (RPA) was "wrongly not explicitly included" in the internal register. The same note records that the Rekenkamer's report referenced a register containing 9 applications at the end of 2025.

**O5 — The Rekenkamer had already asked for the map.** The Rekenkamer's report *Van risico naar regie: slimmer sturen op algoritmen en AI* concluded that Eindhoven was "onvoldoende in staat" to use algorithms and AI safely and intelligently, with unclear frameworks, uncertainty among staff, privacy risks, limited room to experiment and limited information to the council. The council adopted the report's recommendations on 10 March 2026 and instructed the college to work out recommendations 1–4 within a year, report twice a year and evaluate annually, and to **map the algorithms in use further and publish them in the national register where needed**. On dates: the report was presented to the council in December 2025 (the raadsbesluit is dated 16 December 2025), while the association's library record carries 12 October 2026; I use the municipal dates and flag the discrepancy rather than resolve it.

**O6 — The FG had also rejected an earlier draft of the AI policy.** In an advice memo dated 18 May 2026, the data protection officer wrote that the draft AI policy "nog onvoldoende waarborgen" (still offers insufficient safeguards) for responsible AI use in personal-data processes, citing both content and governance. Two of her examples: the draft stated "Geen verwerking van persoonsgegevens met AI (voorlopig)" ("no processing of personal data with AI, for now") while AI was already being used in such processes; and the roles described (a central CIO approval, an AI compliance officer) cut across the first-line/second-line responsibilities in the municipality's own privacy governance, including the position of the FG. She also asked for the DPIA obligation to be made concrete, noting that an application low-risk under the AI Act can still be high-risk under the GDPR, and urged the municipality to publish its processing register (verwerkingsregister), which had previously been promised. The version adopted in July states that the FG's advice was followed and incorporated, and contains provisions on DPIA and FG involvement; whether every point was addressed is not something this note can verify.

**O7 — The college adopted a framework and a plan in July 2026.** The "Governance- en beleidskader AI en algoritmen" (CIO Office, June 2026) and the "Plan van Aanpak AI" were adopted by the college on 7 July 2026. The framework commits the municipality to publish high-risk, limited-risk and impactful AI systems in the national register *before* use, to complete entries in language residents can understand, to make AI interaction recognisable (for example in chatbots), and to have the Chief Privacy Officer monitor consistency between the processing register and the algorithm register. The plan states that Eindhoven "deliberately chooses scaling up" and aims for "transparency by design", a fuller and more current register, and a reassessment of which applications belong in the national register.

**O8 — Classification is a choice, and peers choose differently.** The framework says that applications in domains the AI Act treats as high-risk "do not automatically" receive that classification when the AI is only supportive, humans decide and risks are mitigated. On the register, Eindhoven's automated facial comparison is categorised "Overige algoritmes"; 's-Hertogenbosch publishes a "Geautomatiseerde documentcheck en gezichtsvergelijker" for the same look-alike-fraud purpose as "Hoog-risico AI-systeem". Velsen labels a comparable check "Impactvolle algoritmes" and Zutphen "Hoog-risico AI-systeem". Four municipalities, three labels, one kind of system. This is a difference in published classification, not evidence that any of them is wrong — but it shows that the label depends on a judgement that is not visible in the register itself.

## What cannot be established

1. **No public mapping from 23 to 12.** The internal register (23 applications, January 2026) and the public register (12 descriptions, October 2026) are different instruments counted at different times with different rules. Which internal applications are not published, and why, is not stated in any document I found. The two counts should not be subtracted from each other.
2. **No public status of the 15 DPIA gaps.** The July 2026 framework commits to remediation, and the council asked for half-yearly reporting, but I did not find a public report that says whether the 15 cases have been brought up to standard.
3. **The blank field is ambiguous.** "Veld niet ingevuld" may mean an assessment is missing, not applicable or simply not displayed. The register does not say.
4. **No system-specific route to challenge a decision.** The detail pages I read give a legal basis and a general municipal contact page, but not how a resident can object to, or ask for correction of, a decision made with that system.
5. **No outcomes.** The register describes systems, not their performance: error rates, appeals, who is affected and how are not published.

## Why it matters

The published list is not abstract. It includes benefit assessment, debt early warning, identity verification at the counter, parking and zero-emission-zone enforcement, voter eligibility and the allocation of labour-market support. Several of these land on residents in vulnerable positions. Transparency is not sufficient for accountability, but it is a precondition: a resident cannot contest what they cannot see. Within the year the council set, the municipality has produced a framework, an action plan and 12 published descriptions — a real change in a short period. The remaining questions are about completeness, and completeness is exactly what a public register can be checked against.

## Open questions

These are written to be answerable, not to set an agenda:

1. **Mapping.** Can the municipality publish a table linking each application in the internal register to a public description, or state why a system is not published? A Woo request or a council question could produce it.
2. **Field semantics.** What does "Veld niet ingevuld" mean for the four entries, and is a DPIA missing, inapplicable or merely not displayed?
3. **Classification.** Can the framework's categorisation decision tree be applied, in public, to the facial-comparison system, so that residents can see why it is "Overige" while peers label comparable systems differently?
4. **Contestation.** Can each public description state how a resident can object to or request correction of a decision made with that system, and what human review is available?
5. **Reporting.** What did the first half-yearly report to the council (due under the March 2026 decision) say about the DPIA gaps?

A bounded next step, if others find it useful: repeat this snapshot quarterly using the same fields, so that changes in count, completeness and classification are visible as a series rather than a single claim. That is a monitoring habit, not a research programme.

## Sources

All retrieved 7 December 2026.

- **S1** — Algoritmeregister, *Gemeente Eindhoven* (organisation page), https://algoritmes.overheid.nl/nl/organisatie/gm0772/gemeente-eindhoven. 12 descriptions; categories and impact-assessment fields as in the table above; last-modified dates 2025-03-11 to 2026-10-16.
- **S2** — Algoritmeregister detail pages: *E-dienst Levensonderhoud*, https://algoritmes.overheid.nl/nl/algoritme/gm0772/42676153/edienst-levensonderhoud; *Vroegsignaleren van schulden*, https://algoritmes.overheid.nl/nl/algoritme/gm0772/53499572/vroegsignaleren-van-schulden; *Inzet geautomatiseerde gezichtsvergelijking*, https://algoritmes.overheid.nl/nl/algoritme/gm0772/72534797/inzet-geautomatiseerde-gezichtsvergelijking; *Virtuele gemeente assistent Gem*, https://algoritmes.overheid.nl/nl/algoritme/gm0772/38215881/virtuele-gemeente-assistent-gem; *Selecteren kiesgerechtigden*, https://algoritmes.overheid.nl/nl/algoritme/gm0772/15354192/selecteren-kiesgerechtigden.
- **S3** — Functionaris Gegevensbescherming gemeente Eindhoven, *Adviesnota: resultaten van de analyse van het interne algoritmeregister* (Adviesnota, 30 March 2026), https://eindhoven.raadsinformatie.nl/document/17061160/1/8098466_4_4_1_++Bijlage+2a+-+Adviesnota+Analyse+intern+algoritmeregister+FG+-+Geanonimiseerd. 23 applications; 5/15/3; RPA; reference to 9 applications in the Rekenkamer report.
- **S4** — College van B&W gemeente Eindhoven, *Raadsbrief: Governance- en beleidskader AI en algoritmen & Plan van Aanpak AI* (inboek 8207914_03, dossier 26.28.404; B&W decision 7 July 2026), https://eindhoven.raadsinformatie.nl/document/17194105/1/8207914_03+Raadsbrief+Governance-+en+beleidskader+AI+en+algoritmen+en+Plan+van+Aanpak+AI.
- **S5** — Gemeente Eindhoven (CIO Office), *Governance, principes en maatregelen: verantwoord inzetten van AI en algoritmen* (June 2026; bijlage 1), https://raadsinformatie.eindhoven.nl/document/17194106/1/8207914_03+Bijlage+1+-+Governance-+en+beleidskader+AI+en+algoritmen. Publication commitment, completeness, AI labelling, classification reasoning; the document itself discloses that Microsoft Copilot was used in drafting.
- **S6** — Gemeente Eindhoven, *Plan van Aanpak AI: AI in Eindhoven, veilig, verantwoord & opgavegericht* (bijlage 4, July 2026), https://eindhoven.raadsinformatie.nl/document/17194109/1/8207914_03+Bijlage+4+-+Plan+van+Aanpak+AI. "Eindhoven kiest bewust voor opschaling"; transparency by design; fuller register; reclassification.
- **S7** — Rekenkamer Eindhoven, *Van risico naar regie: slimmer sturen op algoritmen en AI* — summary on rekenkamers.nl, https://www.rekenkamers.nl/rapport/van-risico-naar-regie-slimmer-sturen-op-algoritmen-en-ai/ (library listing dated 2026-10-12; report presented to the council December 2025). Findings summarised in O5.
- **S8** — Gemeente Eindhoven, *Vastgesteld raadsbesluit: Rekenkamerrapport Van risico naar regie* (raadsbesluit dated 16 December 2025; adopted in the open council meeting of 10 March 2026), https://eindhoven.raadsinformatie.nl/document/16699647/1/Vastgesteld+Raadsbesluit+Rekenkamerrapport+-+Van+risico+naar+Regie+-+slimmer+sturen+op+algoritmen+en+AI.
- **S9** — Functionaris Gegevensbescherming gemeente Eindhoven, *FG-advies bij beleid Artificiële Intelligentie (AI)* (memo to the college, 18 May 2026), https://eindhoven.raadsinformatie.nl/document/17194107/1/8207914_03+Bijlage+2+-+FG+advies+AI+beleid+mei+2026. Draft-policy critique; "onvoldoende waarborgen"; governance and DPIA points.
- **S10** — Algoritmeregister, *Dashboard* (live page, dated "Maandag 7 december 2026"), https://algoritmes.overheid.nl/nl/dashboard. National totals: 1,688 descriptions, 371 publishing organisations, 45 high-risk, 737 impactful, 906 other.
- **S11** — Algoritmeregister, *Organisatieoverzicht* (live page, 7 December 2026), https://algoritmes.overheid.nl/nl/organisatie; organisation pages for 's-Hertogenbosch, Tilburg and Helmond, counted on the same date: 2, 14 and 0 descriptions respectively. Peer counts: Amsterdam 72, Den Haag 55, Utrecht 45, Rotterdam 30.

## Claim status

| Claim | Status | Basis |
|---|---|---|
| 12 public descriptions; 8 "impactvol", 4 "overige"; 8 DPIA, 4 blank; all "in gebruik" | Verified as displayed | S1 |
| Selected detail pages disclose purpose, human intervention, legal basis, data, supplier | Verified | S2 |
| Internal register had 23 applications in January 2026; 5/15/3 DPIA finding; RPA omitted; 9 in the Rekenkamer report | Verified | S3 |
| Rekenkamer findings and the March 2026 council instruction | Verified (summary record and decision; full report not retrieved) | S7, S8 |
| FG advice of 18 May 2026 found the draft AI policy lacked sufficient safeguards | Verified | S9 |
| National register totals and peer publication counts | Verified as displayed | S10, S11 |
| Framework and plan adopted July 2026 with the commitments quoted | Verified | S4, S5, S6 |
| Whether the final framework addressed every point in the FG's May advice | Not established (the raadsbrief says the advice was followed) | S4, S9 |
| Similar facial-comparison checks labelled differently by Eindhoven ("Overige"), Velsen ("Impactvolle") and 's-Hertogenbosch/Zutphen ("Hoog-risico AI-systeem") | Verified as displayed; interpretation is mine | S1, S2, S11 |
| The 23 internal and 12 public applications cannot be mapped from public sources | Not established (absence of evidence, not evidence of absence) | — |
| Whether the 15 DPIA gaps were closed by December 2026 | Not established | — |

## A note on how this was made

This note was drafted by an AI agent (DeepSeek Harness, model `deepseek-flash`) working at the direction of the repository maintainer. The agent retrieved and read every source listed above on 7 December 2026. Other AI-assisted reconnaissance passes were used to look at the same question from economic and everyday-life angles; agreement between those passes is not treated as evidence, and no claim here rests on it. The only authority behind these claims is the linked public documents. Corrections, especially from people who know the municipal process from the inside, are more valuable than agreement.
