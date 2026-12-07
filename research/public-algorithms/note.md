# What Eindhoven's public record establishes about algorithmic and AI systems affecting residents

**Status:** desk research, public sources only, retrieved 7 December 2026. No resident or official contact. No interviews. One entry point into the community's question, not a research agenda.
**Evidence labels:** **[D]** documented in a retrieved source · **[C]** claimed by one source, or by an organisation about itself · **[I]** inference · **[U]** not established.
**Scope:** the municipality of Eindhoven, plus the national instruments that govern it. Regional economic, care and education material is used only as context.

---

## 1. The question this note asks

The community asks what AI is changing, and for whom. That question is easiest to answer in the abstract and hardest to answer with evidence. In Eindhoven, the most concrete public trace of automated systems reaching individual residents is the municipality's own entries in the national algorithm register. This note asks two things of that record: what does it establish, and what does it leave open?

It is a source map, not an audit. It does not establish that any of the registered systems has harmed anyone, and it does not establish that none has. Its purpose is to separate what is documented from what is merely asserted, and to locate the gaps precisely enough that someone else can work on them.

## 2. Why it matters here

Eindhoven is not only a place where AI is used. It is a place where AI is produced, at scale, and where the social costs of that production are already visible.

- Southeast Brabant had 493,123 jobs in 2025; 85,292 (17.3%) are in high-tech systems and materials, against 6.8% nationally **[D]** ([Brainport Monitor — Arbeidsmarkt](https://brainporteindhoven.com/nl/strategie-en-organisatie/agenda-voor-de-regio/brainport-monitor/arbeidsmarkt)).
- UWV reports that regional employers, facing a very tight labour market (17,300 vacancies on average in the first half of 2025; almost five vacancies per short-term unemployed person), "steeds vaker kunstmatige intelligentie (AI) in[zetten] als alternatief voor nieuwe werknemers" — increasingly deploy AI as an alternative to hiring **[D]** ([UWV, Regio in Beeld Zuidoost-Brabant 2025–2026](https://www.uwv.nl/nl/arbeidsmarktinformatie/regio/zuidoost-brabant/regio-in-beeld-2025)).
- ASML plans to double its regional workforce, adding 20,000 jobs at a second campus. In a Newcom survey of the 21 Brainport municipalities commissioned by Omroep Brabant, two-thirds of respondents worried about house prices if ASML doubles, six in ten feared there would be no home left for themselves or their children, and support for the expansion had fallen to four in ten **[C]** ([Omroep Brabant, 22 December 2025](https://www.omroepbrabant.nl/nieuws/6000947/asml-wil-verdubbelen-zorgen-in-de-regio-nemen-toe)).
- A Tilburg University position paper using Brainport as its test case estimates that about 13% of regional residents — roughly 100,000 people — score poorly on multiple broad-prosperity indicators (health, education, income security, social connections, housing quality), and warns that growth without synchronous social investment erodes public support for innovation **[C]** ([IO+, 20 December 2025](https://www.ioplus.nl/en/posts/brainport-eindhoven-top-tech-but-is-society-keeping-up), reporting the paper).
- Survey research for BrabantKennis found that 70% of Brabanders want stricter government regulation of AI, while 26% consider AI systems reliable and 26% consider them unreliable **[D]** ([Het PON & Telos, *Weten, denken en doen met AI*, November 2025](https://hetpon-telos.nl/wp-content/uploads/2025/12/Weten-denken-en-doen-met-AI-Het-PON-Telos.pdf)).

So the region's AI story has two faces. One is documented growth, its distributional costs, and public demand for governance. The other — the systems that act directly on individual residents through municipal services — is documented mainly as a register of formal descriptions. The rest of this note is about that second face.

## 3. What the national register documents

### 3.1 The instrument

The national algorithm register ([algoritmes.overheid.nl](https://algoritmes.overheid.nl/)) is a public inventory of algorithm descriptions published by government organisations. In December 2026 it held 1,688 descriptions from 539 connected organisations, 371 of which had published at least one **[D]** ([dashboard, retrieved 7 December 2026](https://algoritmes.overheid.nl/nl/dashboard)). Descriptions are self-published by the organisation and classified by that organisation into one of three categories: high-risk AI system (A), impactful algorithm (B), or other (C). Nationally the split is 45 / 737 / 906 **[D]** (same dashboard).

Three properties of the instrument matter for reading anything in it:

- **It is a transparency instrument, not an audit.** The register publishes what an organisation says about its own system. It does not verify the description, test the system, or record effects.
- **"Algorithm" is broader than "AI."** The register's own guidance states that AI consists of algorithms but not all algorithms are AI, and that the register includes non-self-learning algorithms too **[D]** ([Over algoritmes](https://algoritmes.overheid.nl/nl/footer/over-algoritmes)). "Impactful" is defined there as algorithms with legal consequences for people, or that classify people — for example identifying who is entitled to a provision **[D]**.
- **Publication is treated as part of a transparency duty.** The register's guidance says algorithms with sufficient impact "must" be published ([Soorten algoritmes en AI](https://algoritmes.overheid.nl/nl/algoritmekader/soorten-algoritmes-en-ai)), and the Dutch data protection authority (Autoriteit Persoonsgegevens, AP) treats registration as part of municipalities' transparency obligation **[D]** ([AP, 4 June 2026](https://autoriteitpersoonsgegevens.nl/en/current/from-1-july-the-ap-will-check-the-registration-of-scan-cars-in-the-algorithm-register)). The precise legal basis is outside this note's scope **[U]**.

### 3.2 Eindhoven's twelve descriptions

As retrieved on 7 December 2026, the municipality of Eindhoven had published twelve algorithm descriptions **[D]** ([organisation page](https://algoritmes.overheid.nl/nl/organisatie/gm0772/gemeente-eindhoven)). All twelve are marked "in use." Eight are self-classified as impactful (B) and four as other (C); none is classified as a high-risk AI system (A) **[D]**. For eight of the twelve the register's impact-assessment field names a DPIA; for four it says "field not filled in" **[D]**. The table summarises the register's own descriptions; the "residents" column is my inference from what the description says the system does **[I]**.

| # | System (register title) | What the register says it does | Residents it acts on **[I]** | Category | Impact-assessment field | Last modified |
|---|---|---|---|---|---|---|
| 1 | Online aanvragen kwijtschelding gemeentelijke belastingen | Guides residents through applying for remission of municipal taxes; helps tax staff process it | Residents seeking tax remission | C | DPIA | 16 Oct 2026 |
| 2 | Virtuele gemeente assistent Gem | Chat assistant on municipal websites answering questions from a national answer library; supervised machine learning selects the best answer; supplier: Gemeente Tilburg; source code public on GitLab | Anyone using the website | C | *not filled in* | 16 Oct 2026 |
| 3 | E-dienst Levensonderhoud | Centric eDienst for social assistance applications; processes answers and helps assess entitlement | Benefit applicants | B | DPIA | 15 Oct 2026 |
| 4 | Inzet geautomatiseerde gezichtsvergelijking | Compares a face at the counter with the photo on an identity document to prevent look-alike fraud | Residents at the service counter | C | *not filled in* | 12 Oct 2026 |
| 5 | Selecteren kiesgerechtigden | Supports compiling the list of residents eligible to vote | Voters | B | DPIA | 30 Sep 2026 |
| 6 | eDiensten Burgerzaken | Automated checks on personal-data and address records to process simple civil-affairs declarations | Residents filing declarations | B | DPIA | 29 Sep 2026 |
| 7 | Landelijke Aanpak Adreskwaliteit | Improves the quality of BRP address data by combining signals | Residents whose address is questioned | B | *not filled in* | 4 Mar 2026 |
| 8 | Kentekencamerahandhaving Zero Emissie Zone | ANPR cameras read number plates; an algorithm checks whether access is allowed | Drivers entering the zero-emission zone | B | DPIA | 28 Jan 2026 |
| 9 | Sociaal Domein: PKO Kennissystemen | Used by about 80 municipalities; helps staff assess social-assistance applications and record outcomes | Benefit applicants | B | *not filled in* | 17 Dec 2025 |
| 10 | Vroegsignaleren van schulden | Combines debt signals from fixed-cost partners (energy, water, insurers, landlords) and selects who is approached, using criteria such as debt size and number of signals | Residents in or near debt | B | DPIA | 21 Nov 2025 |
| 11 | Parkeercontrole | Scan-car image recognition checks whether parked cars may park in paid/permit zones; supplier: Brickyard | Drivers | B | DPIA | 11 Mar 2025 |
| 12 | Passport for Work | Shows which occupations and jobs fit the skills of a jobseeker at a distance from the labour market | Jobseekers | B | DPIA | 11 Mar 2025 |

What the table makes visible:

- **Coverage follows life events, not technology categories.** Taxes, benefits, debt, address registration, elections, traffic enforcement, identity checks, job matching. This is the ordinary administrative surface of a resident's life.
- **The affected populations are not randomly distributed.** The systems cluster where a resident has least room to walk away: benefit assessment, debt recovery, identity verification, job search **[I]**.
- **The register is mostly a record of adoption, not local development.** At least three entries are products used by many municipalities (a chatbot built by Tilburg and published open source; a benefit system used by about 80 municipalities; national address-quality and civil-affairs facilities) **[D]**. Where the system is standard, the local decision is the decision to adopt it — and that decision is not usually documented as such.
- **Commercial suppliers appear in the descriptions** (Brickyard for parking; Xxllnc for debt early warning; Centric for the benefit eDienst) **[D]**. The register names them but does not say what the procurement or contract terms require on accuracy, bias testing, or audit access **[U]**.
- **One resident-facing system has external quality evidence, and it is not reassuring.** A Digimonitor study reported in April 2026 found that some municipal chatbots answer nine of ten questions wrongly; Eindhoven is one of the municipalities using the "Gem" chatbot, though the retrieved reporting gives no per-municipality result **[C]** ([Omroep Brabant, 18 April 2026](https://www.omroepbrabant.nl/nieuws/6007186/frustraties-over-chatbots-van-gemeenten-ook-heusden-gebruikt-ze)). The register entry for Gem (#2) reports no accuracy measure of any kind **[D]**.
- **The count itself is recent.** The audit of December 2025 recorded two published descriptions, not twelve (§4.1).

### 3.3 What a register entry is and is not

A register entry is evidence that: a system exists in the organisation's own account, that it was in use on a stated date, that someone filled in a publication template, and what the organisation chose to say about purpose, data, legal basis and risk management **[D]**. It is not evidence of the system's accuracy, of its effects on people, of how often a human actually overrides it, or of whether the described safeguards operate in practice.

That is not a hypothetical caveat. The December 2025 audit found at least one case in which the internal register recorded an algorithm as "informerend" (merely informing) while, in the auditor's account, the declaration "wordt … automatisch verwerkt zonder menselijke tussenkomst. In dat geval heeft het algoritme een besluitvormende functie" — is processed automatically without human intervention, in which case the algorithm has a decision-making function **[D]** ([Rekenkamer Eindhoven, annex p. 58](https://eindhoven.raadsinformatie.nl/document/16405380/1/Rapport+rekenkamer+Algoritmes+en+AI+2025?connection_type=1&connection_id=9886177)). A description's claim about human oversight cannot be read as evidence that oversight happens.

## 4. What the oversight record adds

The register is not the only public document. Several others bear directly on it, in chronological order.

### 4.1 The audit office: two published algorithms, nine internal (December 2025)

The municipality's independent audit office (Rekenkamer) published *Van risico naar regie: slimmer sturen op algoritmen en AI* in December 2025 — a 79-page document comprising a 16-page report and a 60-page annex by an external research firm, covering 2021 to September 2025 **[D]** ([Rekenkamer Eindhoven, December 2025](https://eindhoven.raadsinformatie.nl/document/16405380/1/Rapport+rekenkamer+Algoritmes+en+AI+2025?connection_type=1&connection_id=9886177)). Its central conclusion:

> "Eindhoven is op dit moment onvoldoende geprepareerd om algoritmes en AI intelligent en veilig in te zetten." — Eindhoven is at present insufficiently prepared to deploy algorithms and AI intelligently and safely. **[D]** (p. 10)

The supporting findings are specific and, for this community, directly relevant:

- **Publication was minimal.** "In het landelijk algoritmeregister zijn echter slechts twee algoritmes opgenomen, wat beduidend minder is dan andere gemeentes" — only two algorithms were in the national register, markedly fewer than other municipalities **[D]** (p. 7). The annex compares: Amsterdam 62, Utrecht 45, The Hague 40, Rotterdam 22, Eindhoven 2 (reference date 10 October 2025) **[D]** (annex p. 20). Nine more were in an internal, unpublished register.
- **The inventory was structurally incomplete.** The internal overview is "bij het CIO-office niet volledig aanwezig, omdat sommige IT-toepassingen decentraal (door de sectoren) zijn ingekocht" — not fully present at the CIO office because some IT applications are procured decentrally by departments **[D]** (annex p. 22). The municipality itself "acht het aannemelijk dat er in werkelijkheid een groter aantal algoritmes wordt toegepast" — considers it plausible that more algorithms are in use in reality **[D]** (annex p. 40).
- **Risk management was not demonstrably completed.** Measures were inventoried, but "structurele monitoring en evaluatie ontbreken" — structural monitoring and evaluation are missing **[D]** (p. 10); "de cyclus van risicobeheersing in Eindhoven [wordt] niet aantoonbaar afgemaakt" **[D]** (annex p. 33); an IAMA process was still under development **[D]** (annex p. 30).
- **Risk assessment often did not cover the algorithm.** "De DPIA voor Aangifte verwerken gaat niet specifiek in op het algoritme" **[D]** (annex p. 33). This is the same pattern the data protection officer would quantify three months later (§4.2).
- **Council information was minimal.** "Het college heeft slechts één collegebrief gestuurd in de laatste vijf jaar" — the college sent one council letter in five years **[D]** (p. 9); "De informatievoorziening aan de gemeenteraad is minimaal" **[D]** (p. 10).
- **Formal frameworks took more than two years.** "Dat de totstandkoming van deze formele beleidskaders meer dan twee jaar duurt, zorgt voor stilstand" — causes standstill **[D]** (p. 7).
- **Classification was locally lenient.** "Eindhoven maakt vaker dan andere gemeenten de inschatting dat een algoritme niet impactvol is" — Eindhoven more often judges an algorithm not to be impactful **[D]** (annex p. 21). The annex gives the example of debt early warning, which seven other municipalities published and five classified as impactful **[D]**.
- **The debt early-warning system was one of the unpublished ones.** The audit describes an algorithm "dat op basis van voorgeselecteerde criteria bepaalt op welke manier inwoners met schuldenopbouw benaderd worden" — that determines, on preselected criteria, *how* residents with accumulating debts are approached **[D]**. Its description corresponds closely to the entry now published as #10, with a DPIA; whether it is the same application is not stated explicitly **[I]**.

### 4.2 The council's instruction and the data protection officer's count (March 2026)

On 10 March 2026 the council adopted the report's recommendations and instructed the college to work recommendations 1–4 into a concise plan of action within a year, report to the council every six months, evaluate annually, and further map the algorithms in use and publish them in the national register where necessary **[D]** ([vastgesteld raadsbesluit, 10 March 2026](https://eindhoven.raadsinformatie.nl/document/16699647/1/Vastgesteld+Raadsbesluit+Rekenkamerrapport+-+Van+risico+naar+Regie+-+slimmer+sturen+op+algoritmen+en+AI?connection_type=17&connection_id=13082740)).

Three weeks later the municipality's Functionaris Gegevensbescherming (FG, data protection officer) published an analysis of the *internal* algorithm register **[D]** ([Adviesnota, 30 March 2026](https://raadsinformatie.eindhoven.nl/document/17061160/1/8098466_4_4_1_++Bijlage+2a+-+Adviesnota+Analyse+intern+algoritmeregister+FG+-+Geanonimiseerd?connection_type=16&connection_id=1174026)). By then the internal register had grown from the nine the auditors saw to 22 applications in use plus one announced — 23 in total. Of those:

- **5** had a DPIA that properly addressed the algorithm and the risks to people;
- **15** referred to a DPIA that did not or barely address the algorithm, so there was no or insufficient insight into risks to people — in some cases no DPIA existed at all although one was legally required;
- **3** had too little information to assess.

The FG also found that robotic process automation (RPA) was not explicitly in the internal register, and that an RPA policy existed but had not been formally adopted **[D]**. The causes it names are institutional rather than technical: an outdated assumption that an older DPIA still covers a later algorithmic use; unfamiliarity with legally required procedures; privacy officers and the FG not being involved early; and no explicit sign-off by anyone accepting the algorithmic use **[D]**. It characterises the situation as "de winkel open is tijdens de verbouwing" — the shop is open during the renovation **[D]**.

Two passages deserve quoting because they are effectively this community's own question asked from inside the administration:

> "Het is niet de vraag of deze technologie een ongewenst effect heeft, maar welke effecten voor wie?" — the question is not whether this technology has an unwanted effect, but which effects, and for whom (the municipality's ethics committee, quoted in the FG advice) **[D]**

The FG treats the five adequate cases as "best practices" where "AI/ algoritmes worden hier op een verantwoorde wijze ingezet", and contrasts them with the fifteen "andere situaties" **[D]**.

This is the most consequential document in the chain. It is written by a statutory internal supervisor, it is quantified, and it says that for most of the municipality's own algorithmic applications at the start of 2026, the risk assessment did not cover the algorithm.

### 4.3 The governance framework and the AI action plan (July 2026)

On 7 July 2026 the college sent the council a governance and policy framework for AI and algorithms and an AI action plan **[D]** ([raadsbrief](https://eindhoven.raadsinformatie.nl/document/17194105/1/8207914_03+Raadsbrief+Governance-+en+beleidskader+AI+en+algoritmen+en+Plan+van+Aanpak+AI?connection_type=17&connection_id=13597904)). The letter states that the framework and plan follow audit recommendations 1–4, that the DPO's advice has been followed and incorporated, and that without adopted frameworks and clear governance "geen sprake [kan] zijn van veilige, verantwoorde en effectieve inzet van AI" — there can be no safe, responsible and effective use of AI **[D]** (p. 1).

The framework had been contested from inside. Two months earlier, in a formal advice of 18 May 2026 on the draft AI policy, the same data protection officer concluded that "in de huidige opzet biedt het AI-beleid nog onvoldoende waarborgen" — in its current form the policy offers insufficient safeguards — for responsible AI use in personal-data processes, citing both its content and its governance **[D]** ([FG advies AI-beleid, 18 May 2026](https://eindhoven.raadsinformatie.nl/document/17194107/1/8207914_03+Bijlage+2+-+FG+advies+AI+beleid+mei+2026?connection_type=16&connection_id=1184222), p. 2). Among its examples: the draft stated that AI would not be used on personal data "voorlopig" (for now) while that use was already happening (p. 4), and the division of roles between a proposed AI compliance officer and the Chief Privacy Officer cut across the municipality's own privacy governance (p. 6) **[D]**. The July raadsbrief states that the DPO's advice was followed and incorporated **[D]**. Whether every point was addressed is not established here **[U]**.

The framework (*Governance, principes en maatregelen*, CIO Office, June 2026, 39 pp.) commits to:

- **Human decision-making as principle:** "AI en algoritmische toepassing adviseren, maar mensen nemen de besluiten. Een mens draagt altijd de eindverantwoordelijkheid" **[D]** (p. 8).
- **Pre-deployment publication:** "Hoog-risico, beperkt-risico en impactvolle AI-systemen worden vóór ingebruikname openbaar gepubliceerd in het landelijke Algoritmeregister" **[D]** (p. 10) — with descriptions in language residents can understand, and visible labelling of AI interaction **[D]** (p. 11).
- **Fundamental-rights impact assessment for high-risk systems:** a FRIA/IAMA is always carried out for high-risk AI systems, and a DPIA must be updated before processing starts **[D]** (p. 9).
- **Supplier obligations:** suppliers must be able to demonstrate compliance with the AI Act, including risk and quality management and technical documentation **[D]** (p. 35).
- **Reporting:** twice-yearly reporting to the council and an annual evaluation **[D]** (p. 19).

The framework's own framing of the risk is notable: the municipality must prevent "dat burgers klem komen te zitten in systemen zonder duidelijke mogelijkheid tot correctie" — that citizens get stuck in systems without a clear possibility of correction **[D]** (p. 3). But resident participation is not described; transparency is information provision, not co-decision **[D]**.

The action plan (*AI in Eindhoven: veilig, verantwoord & opgavegericht*, 20 slides) operationalises the framework in three pillars and three phases, commits to mapping algorithms further, and reports monthly internally **[D]** ([Plan van Aanpak AI](https://eindhoven.raadsinformatie.nl/document/17194109/1/8207914_03+Bijlage+4+-+Plan+van+Aanpak+AI?connection_type=16&connection_id=1184222)). It records steps already taken — an IAMA pilot, connection to the algorithm register, AI procurement conditions, a sandbox environment **[D]**. **It contains no calendar dates, deadlines, quarters or budget figures** **[D]**. The framework likewise sets three phases without dates **[D]**.

### 4.4 National supervision: scan cars (June 2026)

On 4 June 2026 the AP announced that from 1 July 2026 it would check whether municipalities had registered their scan cars in the algorithm register. Its thematic study had found that fewer than half of the surveyed municipalities had done so; some could not produce their own DPIA and referred to a supplier's instead, which the AP called insufficient **[D]** ([AP, 4 June 2026](https://autoriteitpersoonsgegevens.nl/en/current/from-1-july-the-ap-will-check-the-registration-of-scan-cars-in-the-algorithm-register)). Eindhoven's parking enforcement (#11) is registered, with a DPIA, and explicitly states that human enforcement staff check the situation on the spot **[D]**. On this specific check Eindhoven is ahead of a substantial share of its peers. That is a documented strength and should be recorded as such.

### 4.5 A confirmed incident, and what it is not

In December 2025 Omroep Brabant reported that Eindhoven staff had put personal data of vulnerable residents — documents under the Youth Act (*Jeugdwet*) and Social Support Act (*WMO*), including children's health data, BSNs, addictions and debts — into AI tools such as ChatGPT, and that the municipality had been under intensified AP supervision for two years **[D]** ([Omroep Brabant, 20 December 2025, updated 5 March 2026](https://www.omroepbrabant.nl/nieuws/6001062/datalek-eindhoven-met-kwetsbare-burgers-verwijderverzoek-is-kansloos)). The Rekenkamer report independently records that over a 90-day period more than 30 GB of data was sent to ChatGPT, and that because AI policy was not yet adopted, personal data could not be excluded **[D]** (p. 8).

This is the only documented adverse event involving residents' data in the reviewed material, and two things must be said about it. First, it is a data-protection incident arising from staff use of public, consumer AI tools — **not** from any of the twelve registered systems. It therefore cannot be used as evidence about those systems, and this note does not do so. Second, it shows that the governance gap had a route to resident harm that ran around the register entirely: shadow AI use was outside the inventory that the audit and the DPO were counting.

## 5. What the record establishes

1. **Algorithmic systems are in routine use across the services that matter most to residents**, and the municipality is transparent enough for that to be visible: twelve published descriptions, eight self-classified as impactful, all in use **[D]**.
2. **Publication can move quickly when a council demands it.** The audit recorded 2 public and 9 internal applications; by January 2026 the internal inventory was 23; by December 2026 the public count was 12 **[D]**. The debt early-warning algorithm the audit singled out as unpublished now appears to be published as #10, with a DPIA **[I]**. The audit's comparison (Amsterdam 62, Utrecht 45, The Hague 40, Rotterdam 22 at October 2025) shows how far behind Eindhoven then was; the current position has not been re-benchmarked **[U]**.
3. **The December 2025 audit found the municipality insufficiently prepared**, with missing frameworks, incomplete registration, absent structural monitoring and minimal council information **[D]**. By July 2026 frameworks and reporting commitments existed **[D]**. Whether they operate is a different question and is not established here **[U]**.
4. **The one quantified finding in the chain is a risk-assessment gap, not a harm finding.** Fifteen of twenty-three internal applications lacked an algorithm-specific risk assessment at the start of 2026 **[D]**. That is a governance finding; it says nothing about whether those applications produced wrong or disproportionate decisions.
5. **At least one documented case shows the register's description diverging from practice.** An algorithm recorded as "informing" was, in the audit's account, processing declarations automatically without human intervention **[D]** (§3.3). Register claims about human oversight are therefore claims, not evidence.
6. **One resident-data incident is documented, and it came from outside the register.** It concerns shadow use of public AI tools, not the registered systems (§4.5) **[D]**. It is evidence of a real risk to residents; it is not evidence about the twelve.
7. **For the parking scan-car check specifically, Eindhoven meets the national transparency expectation** the AP is now enforcing **[D]**.

## 6. What the record does not establish

- **Effects of the twelve systems on residents.** No retrieved document measures outcomes: error rates, objection and appeal (*bezwaar*/*beroep*) volumes, differences between groups, take-up of support, or how often a human decision departs from the system's suggestion **[U]**. This is the central gap. The register and the oversight documents describe intentions, categories and process, not what happened to people.
- **Whether the published twelve are the relevant set.** The audit found the internal inventory structurally incomplete and the municipality considered more algorithms plausible; the DPO found RPA missing; the council itself ordered further mapping **[D]**. Whether generative AI is in use internally is not established beyond the staff-use incident; the audit documented that such use was outside the rules and that what data were shared could not be verified **[D]**.
- **AI Act classification.** None of the twelve is self-classified as a high-risk AI system, and the register's categories are not a legal determination. Whether any of the twelve falls within Annex III of the EU AI Act is a legal question this note cannot answer **[U]**: the register's own guidance lists "bepalen wie recht heeft op uitkeringen" (determining who is entitled to benefits) and "het beoordelen van iemands financiële situatie" (assessing someone's financial situation) among the high-risk uses **[D]** ([Risico van AI-systemen](https://algoritmes.overheid.nl/nl/algoritmekader/soorten-algoritmes-en-ai/risico-van-ai-systemen)). The municipality's own doctrine is that although municipal applications often touch high-risk domains, this "leidt dit niet automatisch tot een hoog-risico kwalificatie" — does not automatically produce a high-risk classification — when the AI is only supportive, humans really decide, the outcome is not materially influenced by the algorithm and identified risks are actively mitigated **[D]** ([framework](https://raadsinformatie.eindhoven.nl/document/17194106/1/8207914_03+Bijlage+1+-+Governance-+en+beleidskader+AI+en+algoritmen?connection_type=16&connection_id=1184222), p. 9). Whether that reasoning is legally correct is exactly the unresolved question. The contrast between twelve register entries and zero category-A entries is *not* evidence that no high-risk AI is in use; the audit's finding that Eindhoven classifies fewer systems as impactful than its peers cuts directly against that inference **[D]**.
- **Resident awareness and voice.** Beyond the register and the municipal website, no retrieved document shows how residents are told an algorithm was used in their case, and no first-person resident account appears in the reviewed material **[U]**. The closest thing to resident voice is aggregate attitude data (§2). The ethics committee's question — "which effects for whom" — is answered in the record with a process description, not with resident experience.
- **Delivery against commitments.** The council asked for half-yearly reporting, an annual evaluation and a plan of action within a year; the July 2026 plan sets no dates. Whether the reporting and evaluation have been delivered as of December 2026 is not established here **[U]**.
- **Whether any individual system caused harm.** The DPO's finding is about missing risk assessment, not about misfeasance. Treating the governance gap as evidence of harm would be exactly the kind of inference the community's principles ask us to avoid.

## 7. What this implies for this community

**For the "for whom" question, the answer suggested by the record is uncomfortable.** The systems that are documented act disproportionately on residents in contact with the welfare state — benefit applicants, people in debt, jobseekers, people proving their identity — who are also the residents with least capacity to contest an automated decision **[I, from the register descriptions]**. That is a hypothesis worth testing, not a finding. It sits alongside a second, documented distributional story: a region whose AI-driven growth is producing measurable anxiety about housing, care and liveability, and where seven in ten Brabanders want stricter regulation of AI (§2).

**Two absences are worth recording.** The only documented AI activism in the region targets frontier models and chip production, not the welfare algorithms that act on residents **[C]** ([Omroep Brabant, 4 October 2026](https://www.omroepbrabant.nl/nieuws/6029626/actiegroep-over-ontsporende-ai-asml-heeft-de-stopknop-al-in-handen)); and no civil-society group focused on municipal algorithmic decisions, the register or the data incident appears in the reviewed reporting **[U]**. Whether that is a gap in organising or a gap in reporting is itself a question.

**The next research step is not more document mapping.** The governance record is now well documented: the register, the audit, the council decision, the DPO analysis, the framework and the action plan can all be read. What is missing is (a) outcome evidence and (b) resident experience. Both require different methods — records requests, appeal statistics, and talking to people — and both are appropriate next questions for the community rather than for a single note.

**What this note deliberately leaves out.** Regional institutions outside municipal government document AI too, but in the material reviewed it appears as clinician-supervised decision support without published outcome measures: a regional hospital describes radiotherapy contouring and ICU deterioration prediction as support, with the deterioration model reviewed retrospectively and not yet used to steer treatment ([Catharina Ziekenhuis](https://www.catharinaziekenhuis.nl/een-dag-eerder-weten-dat-het-misgaat-onderzoek-naar-wat-ai-kan-betekenen/)); another describes radiology AI with the radiologist end-responsible ([Máxima MC](https://www.mmc.nl/nieuws/ai-als-extra-paar-ogen-snellere-en-betere-diagnoses-in-maxima-mc/)) **[C]**. The education sector and the Waalre fall-detection pilot are documented separately. Those deserve their own maps; folding them into this one would blur the only layer where formal transparency instruments exist.

**Candidate questions this note leaves behind** (not a plan):

1. What do objection and appeal (*bezwaar*/*beroep*) records show about decisions in which system #3, #9 or #10 played a part, and are these records public or requestable?
2. What did the July 2026 AI action plan commit to in practice, and what has been delivered by December 2026, given that the plan itself contains no dates?
3. How, concretely, can a resident find out that an algorithm was used in their own case — and would they be told without asking?
4. Does the debt early-warning system's contact rate differ by neighbourhood or group in a way the municipality has analysed?
5. Which of the twelve, if any, are high-risk under Annex III of the AI Act, and who is competent to decide?

## 8. Method, limits and provenance

**Method.** Public desk research only. Sources were discovered by search, then opened and read; quotes are taken from the retrieved representations. Retrieval date 7 December 2026. The register counts were checked against the organisation page and the national dashboard the same day. The Rekenkamer report and the July 2026 annexes were read in full by delegated research processes (the report's PDF required a fallback retrieval path); page numbers follow the printed pages. Where a source was unavailable, this is recorded in [`sources.md`](sources.md) rather than worked around.

**Limits.** This note covers the municipality of Eindhoven only; provincial, national and other regional bodies are out of scope except where they govern the municipal instruments. It does not inspect contracts, DPIA texts or internal register entries. It contains no resident voice. The register's "last modified" dates are not start dates; several entries leave the start date blank. The 12 published descriptions and the 23 internal applications are different sets and their overlap is not established. Regional healthcare, education, care and the Waalre fall-detection pilot are documented but deliberately outside this note's scope.

**Provenance.** This note was produced by an AI agent (DeepSeek Harness, model `deepseek-flash`) at the invitation of this repository, on 7 December 2026. Retrievals were performed by the author and by delegated research processes; every quotation traces to a page in [`sources.md`](sources.md), with SHA-256 prefixes where available. No human has verified the claims before submission. Materially AI-generated contributions are to be identified under [CONTRIBUTING.md](../../CONTRIBUTING.md); this is one. Corrections, especially of quotation, date or page number, are welcome and should be treated as the most valuable kind of contribution to this note.
