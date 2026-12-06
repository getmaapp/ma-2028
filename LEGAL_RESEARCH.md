# Cannabis Control Conventions, UK Law, and CSC Models — Design Research for Ma

> **Scope:** UN drug-control treaty obligations for cannabis; UK Misuse of Drugs Act 1971 and
> subordinate licensing; Spanish and German cannabis social club (CSC) models; a proposed Chillin
> Rooms longitudinal socioeconomic pilot; mapping of the resulting control concepts onto Ma App
> capabilities (Yoti IDV, roles, feature flags, channels, reporting/moderation with 24h SLA).
>
> **Disclaimer.** This document is design research, not legal advice. It has not been reviewed by
> qualified counsel in any jurisdiction. Treaty interpretation in this field is actively contested
> (see §5); where a position is contested or could not be verified against a primary source, it is
> **flagged inline** with `[FLAG]`.

---

<script type="text/javascript" src="https://cdn.jsdelivr.net/npm/mermaid@10/dist/mermaid.min.js"></script>
<script type="text/javascript">
  document.addEventListener("DOMContentLoaded", function() {
    mermaid.initialize({ startOnLoad: true, theme: 'neutral' });
  });
</script>

## Executive summary

- The 1961 Single Convention (as amended 1972) obliges parties to limit cannabis production, trade,
  use and possession **exclusively to medical and scientific purposes** (Art. 4(c)), to subject any
  permitted cannabis cultivation to the **national-agency control system** (Art. 28(1) importing the
  Art. 23 opium-agency machinery: designated plots, licensed cultivators, crop delivery to the
  agency, state monopoly on import/export/wholesale), to file **annual estimates and statistical
  returns** with the INCB (Arts. 19–20), to licence trade and distribution (Arts. 29–30), and to
  criminalise a defined catalogue of conduct (Art. 36) — **subject to express constitutional and
  domestic-law carve-outs** and a treatment-instead-of-punishment option. The 1971 Convention
  controls isolated cannabinoids (THC in Schedule I) with a parallel licence/prescription/penal
  architecture.
- On **2 December 2020** the CND voted **27–25 with 1 abstention** to delete cannabis and cannabis
  resin from **Schedule IV** of the 1961 Convention; they **remain in Schedule I**. Medical cannabis
  programmes are treaty-compliant when run under the Art. 28/23 machinery; the INCB's constant
  position is that **non-medical adult-use legalisation breaches the conventions** — a position
  Canada, Uruguay, Malta and (as of 2024) Germany do not share. Germany's government argued the
  Konsumcannabisgesetz (KCanG) stays inside treaty limits because the conventions do not compel
  criminalisation of personal consumption, import/export stays licensed and criminal, and club
  supply is non-commercial self-cultivation within a prohibition framework. `[CONTESTED]`
- In the UK, cannabis is **Class B** under the MDA 1971; **ss. 4–6** criminalise production, supply,
  possession, possession with intent to supply, and cultivation of *any* cannabis plant. The MDR
  2001 place cannabis in **Schedule 1**; **SI 2018/1055** (in force 1 November 2018) moved
  *cannabis-based products for medicinal use in humans* (CBPMs) to **Schedule 2**, prescribable only
  by doctors on the **GMC Specialist Register**, with smoking of CBPMs banned except for research
  under reg. 13. Cultivation, production, supply or possession outside an exemption requires a
  **Home Office licence** (the Home Office acts as the UK **National Cannabis Agency** under the UN
  conventions). Industrial hemp is
  licensed only for approved low-THC (≤0.2%) varieties grown outdoors for fibre/seed; flowers and
  leaves remain controlled. **There is no general lawful cannabis social club route in the UK
  today.** However, MDA s. 7 and MDR regs. 5, 12 and 13 already permit bespoke Home Office
  authorisation of production, supply, possession, cultivation and research-premises activities. A
  genuine, protocol-bound research pilot using clubs as licensed research sites and agency-controlled
  supply nodes is therefore legally plausible without primary legislation, subject to complete
  licence coverage, other research approvals and the treaty controls in §2.6. It is not an existing
  exemption for ordinary CSC supply.
- Spain's CSCs operate(d) in a **grey zone**: private consumption and small-scale personal
  cultivation are not criminal, but the Supreme Court's 2015 "CSC cycle" (Ebers STS 484/2015, Three
  Monkeys STS 596/2015, Pannagh STS 788/2015) refused to extend the shared-consumption doctrine to
  large, open-membership associations; regional statutes (Navarra Ley Foral 24/2014, Catalonia Ley
  13/2017) were annulled by the Constitutional Court. Germany's 2024 **Anbauvereinigungen** are, by
  contrast, a fully codified licence regime: ≤500 members, 18+ and German-resident, 25 g/day and
  50 g/month distribution caps (30 g/month and ≤10% THC for 18–21-year-olds), no on-site
  consumption, total advertising/sponsoring ban, non-profit cost-recovery, documented distribution
  kept five years, security and youth-protection concepts, 200 m school-distance rule, destruction
  of non-distributable cannabis.
- §4 maps these control concepts into a **concrete in-app control catalogue** for Ma: Yoti-based
  age/identity tiers, residency checks, per-member quantity ledgers enforcing daily/monthly caps,
  age-tiered THC and quantity limits, home-grower plant-count tracking, distribution logging,
  non-profit accounting transparency, advertising-restriction moderation, audit trails with
  regulator-ready exports, officer/member role separation, and jurisdiction gating via the existing
  fail-closed feature-flag system — plus GDPR special-category-data handling (cannabis club
  membership and medical status are health-adjacent data under Art. 9 GDPR).
- **Bottom line for Ma:** the control catalogue is buildable as jurisdiction-gated infrastructure
  today, but no club-distribution or home-grow distribution feature may be enabled for ordinary UK
  CSC activity. The UK-legal surface today without a bespoke research authorisation is the
  medical-patient community scope Ma already ships. A UK research-pilot surface could be enabled
  only against verified licences, approved premises and a protocol-specific jurisdiction pack (§2.6
  and §4.3). Germany remains the only analysed jurisdiction where the full catalogue maps onto an
  extant, codified general club licence regime.
- **Proposed Liverpool longitudinal case study (§2.7):** a future licensed Chillin Rooms/successor
  site would evaluate net local economic effects and social outcomes for separately consenting
  patients, Gary Youds, staff and licensed growers, plus local residents, businesses and public
  systems. The design includes a specific imprisonment-versus-lawful-participation counterfactual
  for Youds, an independent three-to-five-year protocol and comparison groups. The former CIC was
  dissolved in April 2026 and a successor community interest company, company 17580017, was
  incorporated on 13 November 2026. These are research proposals, not current licences or evidence
  of benefit.

---

## §1 UN drug-control conventions — what they require for cannabis

Primary texts: [Single Convention on Narcotic Drugs, 1961, as amended by the 1972 Protocol (UNODC,
official text)](https://www.unodc.org/pdf/convention_1961_en.pdf) and
[Convention on Psychotropic Substances, 1971 (UNODC, official text)](https://www.unodc.org/pdf/convention_1971_en.pdf);
verbatim cross-check against the Wikisource transcriptions
([1961](https://en.wikisource.org/wiki/Single_Convention_on_Narcotic_Drugs),
[1971](https://en.wikisource.org/wiki/Convention_on_Psychotropic_Substances)).
Cannabis is a "drug" in **Schedule I** (and, until December 2020, also Schedule IV); the **cannabis
plant** is separately controlled (Art. 1(b), (c), (i); Art. 2(6)–(7)). THC and its isomers sit in
**Schedule I of the 1971 Convention**; dronabinol in Schedule II (per the Bundestag research
service's treaty analysis, fn. 29–30 of
[WD/EU-6-3000-024/23](https://www.bundestag.de/resource/blob/959066/2bbc73133791ba5b6ea5bd26a1af6e44/EU-6-024-23-pdf-data.pdf)).

### 1.1 Obligations table by article (1961 Convention, as amended)

| Provision | What it requires (verbatim anchors) | Cannabis relevance |
|---|---|---|
| **Art. 1(b), (c), (i)** | Definitions: "cannabis" = flowering/fruiting tops from which resin is not extracted; "cannabis plant" = any plant of genus *Cannabis*; "cultivation" includes the cannabis plant. | Defines the controlled object for home-grow and club models. |
| **Art. 2(1), (6), (7)** | Schedule I drugs are subject to *all* measures of control (Arts. 4(c), 19, 20, 21, 29, 30, 31, 32, 33, 34, 36); cannabis additionally subject to Art. 28; the cannabis plant to Arts. 22 and 28. | Cannabis gets the full Schedule I control stack **plus** cultivation-specific controls. |
| **Art. 4(c)** | Parties shall take legislative/administrative measures "**subject to the provisions of this Convention, to limit exclusively to medical and scientific purposes the production, manufacture, export, import, distribution of, trade in, use and possession of drugs**". | The core prohibition clause. The phrase "subject to the provisions of this Convention" and the absence of any obligation to criminalise *use* are the hinge of contested reform arguments (§5). |
| **Art. 19** | Annual **estimates** to the INCB: quantities to be consumed for medical/scientific purposes; manufacture inputs; stocks at 31 Dec; special stocks; (for opium poppy: area and location of cultivation). Estimates "shall not be exceeded" (Art. 19(5)). | States running medical cannabis programmes must file cannabis estimates; the INCB confirms or may amend them (Art. 12). |
| **Art. 20** | **Statistical returns** to the INCB: production/manufacture, utilisation, consumption, seizures and disposal, stocks; annual by 30 June; **quarterly** import/export returns. | The reporting backbone; the INCB examines returns for compliance (Art. 13(2)). |
| **Art. 23** | **National opium agencies**: a government Agency designates areas/plots where cultivation is permitted; only Agency-licensed cultivators may grow; each licence specifies the extent of land; cultivators must deliver their **total crops** to the Agency, which purchases and takes possession; the Agency has the **exclusive right** of importing, exporting, wholesale trading and maintaining stocks; functions discharged by a **single government agency if the constitution permits**. | Written for opium, but imported into cannabis by Art. 28(1) — this is the legal basis of the "national cannabis agency" concept (e.g. UK Home Office, German BfArM Cannabis Agency). |
| **Art. 28** | **Control of cannabis.** (1) A party permitting cultivation of the cannabis plant for production of cannabis/cannabis resin "**shall apply thereto the system of controls as provided in article 23**". (2) The Convention "shall not apply to the cultivation of the cannabis plant **exclusively for industrial purposes (fibre and seed) or horticultural purposes**". (3) Parties shall adopt measures to prevent misuse of, and illicit traffic in, **cannabis leaves**. | (1) = the cultivation-licensing/agency duty; (2) = the treaty basis for industrial-hemp regimes; (3) = the clause Germany's Begründung quotes for its hemp rules (§1.4). |
| **Art. 29** | Manufacture of drugs under **licence** (unless state enterprise); control of persons, enterprises, premises; periodical permits specifying kinds and amounts. | Medical-cannabis manufacture licensing. |
| **Art. 30** | **Trade and distribution under licence**; control of all persons/enterprises in trade/distribution; licensed premises; licensing need not apply to persons performing authorised therapeutic/scientific functions (Art. 30(1)(c)). | Distribution licensing — the provision CSC supply collides with unless a state treats club supply as outside "trade" (contested, §5). |
| **Art. 33** | Possession of drugs not lawful except under legal authority. | Baseline possession ban. |
| **Art. 36** | **Penal provisions.** (1)(a): "**Subject to its constitutional limitations**, each Party shall adopt such measures as will ensure that cultivation, production, manufacture, …, possession, offering, offering for sale, distribution, purchase, sale, delivery on any terms whatsoever, …, importation and exportation of drugs **contrary to the provisions of this Convention** … shall be punishable offences when committed intentionally", serious offences liable to imprisonment. (1)(b): for abusers, parties **may** substitute/add **treatment, education, after-care, rehabilitation, social reintegration**. (2): further duties (conspiracy, attempts, recidivism, prosecution/extradition) "**subject to the constitutional limitations of a Party, its legal system and domestic law**". (4): offences "shall be defined, prosecuted and punished in conformity with the **domestic law** of a Party". | The carve-outs ("subject to its constitutional limitations", "its legal system and domestic law", the treatment alternative, and the confinement to conduct "contrary to the provisions of this Convention") are the textual foothold for decriminalisation of personal-use possession. The INCB itself accepts decriminalisation/depenalisation of minor personal-use offences can be consistent with the conventions "as long as certain conditions are met" ([E/INCB/2022/1, foreword and ch. I.D](https://unis.unvienna.org/unis/uploads/documents/2023-INCB/INCB_annual_report-English.pdf)). |
| **Art. 39** | Parties may apply **stricter** national control measures than the Convention requires. | Floor-not-ceiling clause: nothing in the treaties *compels* liberalisation. |
| **Art. 49** | Transitional reservations (e.g. quasi-medical use of opium, coca-leaf chewing) — **no cannabis reservation for recreational use exists**. | Reform states cannot rely on Art. 49 for adult use. |

### 1.2 The 1971 Convention's parallel architecture

- **Art. 5(1)–(2):** limit use of Schedule I substances (which include THC) "as provided in article 2";
  manufacture, export, import, distribution, stocks, trade, use and possession of Schedules II–IV
  substances limited "to medical and scientific [purposes]".
- **Art. 7 (Schedule I special provisions):** prohibit all use except "scientific and very limited
  medical purposes by duly authorized persons" in government-controlled or -approved establishments;
  **special licence** for manufacture/trade/distribution/possession; close supervision; quantity
  restricted to the authorised purpose; **records kept at least two years**; import/export only
  between competent authorities or specially authorised persons.
- **Art. 8 (licences)** and **Art. 9 (prescriptions):** manufacture/trade/distribution under licence;
  supply to individuals on **medical prescription only**.
- **Art. 22 (penal provisions):** verbatim: "(1)(a) **Subject to its constitutional limitations**,
  each Party shall treat as a punishable offence, when committed intentionally, any action contrary
  to a law or regulation adopted in pursuance of its obligations under this Convention…"; (1)(b)
  treatment alternative for abusers; (2) "Subject to the constitutional limitations of a Party, its
  legal system and domestic law" for ancillary offences; (5) offences "defined, prosecuted and
  punished in conformity with the domestic law of a Party". — i.e. the same carve-out structure as
  1961 Art. 36.
- **Art. 23:** stricter national measures permitted.

### 1.3 The December 2020 CND vote (Schedule IV deletion)

At its reconvened 63rd session on **2 December 2020**, the Commission on Narcotic Drugs adopted
**WHO ECDD Recommendation 5.1** by **27 votes to 25, with one abstention**, deleting "cannabis and
cannabis resin" from **Schedule IV** of the 1961 Convention; "they remain in Schedule I … and thus
remain subject to all levels of control of the 1961 Convention"
([CND decision as recorded by the HRB National Drugs Library](https://www.drugsandalcohol.ie/38869/);
[Singapore MHA statement](https://www.mha.gov.sg/media-room/newsroom/the-singapore-government-s-position-on-the-recommendations-of-the-world-health-organisation-expert-committee-on-drug-dependence-on-cannabis-and-cannabis-related-substances-voted-on-at-the-reconvened-63rd-session-of-the-commission-on-narcotic-drugs/) —
recommendations 5.2–5.6 were rejected). Practical effect: recognition of therapeutic value and
easier medical research, **no loosening** of the Schedule I control stack (estimates, returns,
licensing, agency control all still apply). See also
[INCB 2022 report (E/INCB/2022/1), ch. I para. 19](https://unis.unvienna.org/unis/uploads/documents/2023-INCB/INCB_annual_report-English.pdf).

### 1.4 INCB position vs state-party practice

- **INCB position (constant since 2012–13).** The Board holds that legalising non-medical cannabis
  supply and use is incompatible with the conventions: "the legalization of the non-medical and
  non-scientific supply and use of cannabis contravenes the provisions of the [conventions]"
  ([E/INCB/2022/1, foreword](https://unis.unvienna.org/unis/uploads/documents/2023-INCB/INCB_annual_report-English.pdf));
  ch. I §D distinguishes *decriminalisation/depenalisation* (potentially consistent, given the
  proportionality/treatment options in Art. 36(1)(b)) from *legalisation* (inconsistent). The Board
  publicly condemned Uruguay's 2013 law
  ([UNIS/NAR/1186](https://unis.unvienna.org/unis/en/pressrels/2013/unisnar1186.html)) and held
  consultations with Uruguay in January 2021
  ([UNIS/NAR/1429](https://unis.unvienna.org/unis/en/pressrels/2021/unisnar1429.html)). The 2023
  annual report (published March 2024) reiterated concern over Germany and US state reforms
  ([summary](https://abq.news/2024/03/un-board-says-legalization-breaks-treaties/); the Board's own
  [2023 report, French text, para. 892](https://unis.unvienna.org/unis/uploads/documents/2024-INCB/2325540F_INCB_Annual_Report.pdf)
  records Germany's two-pillar plan). `[FLAG]` The 2023 report's Germany passage was verified only
  in the UNIS-hosted French text and secondary coverage; the exact English paragraph wording was not
  extracted.
- **State-party practice contradicts the INCB reading.** Uruguay (Law 19.172, Dec 2013), Canada
  (Cannabis Act, Oct 2018), 19+ US states/DC/territories (as at 1 Nov 2022), Malta (2021), and
  Germany (2024) all permit forms of non-medical adult use; the INCB's own inventory is at
  [E/INCB/2022/1, ch. I paras. 21–27](https://unis.unvienna.org/unis/uploads/documents/2023-INCB/INCB_annual_report-English.pdf).
  No treaty-body sanction beyond dialogue/attention-calling (Art. 14 procedure) has followed.
- **Germany's treaty-compliance argument for the 2024 CanG.** The government's Begründung (BT-Drs.
  20/8704, section "V. Vereinbarkeit mit dem Recht der Europäischen Union und völkerrechtlichen
  Verträgen") asserts the bill "ist mit dem Einheits-Übereinkommen über Suchtstoffe von 1961 in der
  Fassung von 1972 … vereinbar" and argues inter alia from Art. 28(3) (hemp/leaf provisions) and the
  structure of Art. 36 ([quoted passage via Bundestag document copy](https://kripoz.de/wp-content/uploads/2024/12/bt-drs-20-14043.pdf);
  official draft: [BT-Drs. 20/8704](https://dserver.bundestag.de/btd/20/087/2008704.pdf)). The
  supporting analysis, per the Bundestag research service
  ([WD EU-6-3000-024/23](https://www.bundestag.de/resource/blob/959066/2bbc73133791ba5b6ea5bd26a1af6e44/EU-6-024-23-pdf-data.pdf))
  and the earlier WD 2-3000-057/22 documentation, runs: (a) the conventions' penal obligations
  attach to conduct "**contrary to the provisions of this Convention**" and are hedged by the
  constitutional-limitations and domestic-law carve-outs (Art. 36(1)(a), (2), (4)); (b) the 1988
  Convention's Art. 3(2) leaves possession/purchase/cultivation **for personal consumption** subject
  to constitutional principles and "the basic concepts of [the] legal system" — so personal-use
  conduct need not be criminalised; (c) the EU Framework Decision 2004/757/JHA Art. 2(2) likewise
  excludes acts committed "exclusively for … personal consumption as defined by national law",
  which Germany reads as covering limited home cultivation and non-commercial associative supply;
  (d) **import/export stays licensed and criminal** (CanG §2(1) Nr. 5–6), satisfying the
  international-trade controls; (e) club supply is **non-commercial collective self-cultivation for
  own consumption**, argued to fall outside the "trade" the conventions licence — though the
  government dropped its originally planned commercial pilot shops ("Säule 2"), tacitly
  acknowledging that commercial retail could not be defended the same way. `[FLAG]` The Begründung's
  section V was summarised from publicly quoted passages and the Bundestag research services'
  analysis rather than a complete reading of the official rationale. The position is
  `[CONTESTED]`: the INCB rejects it, and critical commentary (e.g. the Bavarian-government
  commissioned [Wegener opinion](https://stmgp.bayern.de/wp-content/uploads/2024/12/gutachten_cannabis-legalisierung.pdf))
  argues club distribution still breaches Art. 4(c)/Art. 30.

---

## §2 UK controls — Misuse of Drugs Act 1971 and the 2001 Regulations

Primary texts: [MDA 1971 (current)](https://www.legislation.gov.uk/ukpga/1971/38),
[ss. 4](https://www.legislation.gov.uk/ukpga/1971/38/section/4),
[5](https://www.legislation.gov.uk/ukpga/1971/38/section/5),
[6](https://www.legislation.gov.uk/ukpga/1971/38/section/6),
[Sch. 2 (Classes)](https://www.legislation.gov.uk/ukpga/1971/38/schedule/2);
[MDR 2001 (SI 2001/3998)](https://www.legislation.gov.uk/uksi/2001/3998/contents/made) incl.
[Sch. 1 as made](https://www.legislation.gov.uk/uksi/2001/3998/schedule/1/made);
[SI 2018/1055](https://www.legislation.gov.uk/uksi/2018/1055/made/data.xml);
Home Office guidance: [Controlled drugs: domestic licences](https://www.gov.uk/guidance/controlled-drugs-domestic-licences)
and [Industrial hemp licensing: application guidance (v1.9, Dec 2025)](https://www.gov.uk/government/publications/industrial-hemp-licensing-guidance/industrial-hemp-licensing-application-guidance).

### 2.1 Classification and core offences

- **Cannabis and cannabis resin are Class B** drugs (MDA Sch. 2, Part II — current consolidated text).
- **s. 4** — "it shall not be lawful for a person (a) to produce a controlled drug; or (b) to supply
  or offer to supply a controlled drug to another"; offences of producing, being concerned in
  production, supplying, offering, being concerned in supply/offers (s. 4(2)–(3)).
- **s. 5** — possession unlawful (s. 5(1)); possession an offence (s. 5(2)); **possession with intent
  to supply** "whether lawfully or not" an offence (s. 5(3)); limited take-possession-to-destroy /
  deliver-to-custody defences (s. 5(4)).
- **s. 6** — "it shall not be lawful for a person to cultivate **any plant of the genus Cannabis**";
  cultivation an offence (s. 6(2)). Note the Home Office's own guidance confirms: "Cultivation of
  cannabis, **regardless of THC content**, is still an offence under section 6 … issued under
  regulation 12 of the Misuse of Drugs Regulations 2001" unless licensed
  ([domestic licences guidance](https://www.gov.uk/guidance/controlled-drugs-domestic-licences)).
- **s. 28** provides the lack-of-knowledge defence referenced throughout ss. 4–6.

### 2.2 Scheduling under the MDR 2001 and the November 2018 change

- **MDR 2001 Sch. 1** (as made) lists "Cannabis and cannabis resin" among drugs "subject to the
  requirements of regulations 14, 15, 16, 18, 19, 20, 23, 26 and 27" — i.e. the most restrictive
  domestic tier: possession/production/supply lawful **only under Home Office licence** (Sch. 1 has
  no recognised medical use), with record-keeping (regs. 19–20), prescription/ordering/marking rules
  (regs. 14–16, 18, 23) and destruction rules (regs. 26–27). `[FLAG]` The per-regulation detail
  (register formats, destruction in the presence of an authorised witness) was verified only to
  schedule-heading level; the reg-number groupings above come from the schedule headings
  of SI 2001/3998 and SI 2018/1055.
- **SI 2018/1055** (*Misuse of Drugs (Amendments) (Cannabis and Licence Fees) (England, Wales and
  Scotland) Regulations 2018*, made 9 October 2018, **in force 1 November 2018**):
  - defines a "**cannabis-based product for medicinal use in humans**" (CBPM): a preparation/product
    that is or contains cannabis, cannabis resin, cannabinol or a cannabinol derivative (not
    dronabinol/stereoisomers), produced for medicinal use in humans, and is a medicinal product or
    an ingredient for one (new definition in reg. 2(1) MDR 2001);
  - inserts **reg. 16A**: a person shall not **order** (prescribe) a CBPM unless it is (a) a "special
    medicinal product" (unlicensed special) **for use in accordance with a prescription or direction
    of a specialist medical practitioner**, (b) an investigational product in a clinical trial, or
    (c) a product with a marketing authorisation; supply must follow such an order;
    "**specialist medical practitioner**" = a doctor on the **GMC Specialist Register** (s. 34D
    Medical Act 1983). **Self-administration by smoking is prohibited**, except for research under
    reg. 13 (reg. 16A(3));
  - moves CBPMs from Sch. 1 to **Sch. 2** MDR 2001 and excepts them from the Misuse of Drugs
    (Designation) Order 2015 (which disapplies the s. 7(4) MDA medical-use carve-out);
  - waives licence fees where the Secretary of State so determines (amendment to the 2010 Fees
    Regulations).
- **What the 2018 change actually permits:** only prescription-initiated access by **specialist
  doctors** (not GPs acting alone), mainly unlicensed "specials" prescribed on a named-patient
  basis; pharmacy dispensing against that prescription; licensed production/possession/supply in the
  supply chain. It does **not** legalise any non-prescribed possession, home growing, or any form of
  collective/club supply. Corroborated by the Home Office: "Specialist doctors can lawfully
  prescribe cannabis-based products for medicinal use in humans listed in schedule 2 … **without a
  controlled drugs licence**. Companies that want to possess, manufacture, produce, supply, import
  or export CBPMs **need a controlled drugs licence**"
  ([domestic licences guidance](https://www.gov.uk/guidance/controlled-drugs-domestic-licences);
  [Home Office Circular 018/2018 via Cannabis Industry Council copy](https://www.cicouncil.org.uk/app/uploads/2023/11/CIC23_04.2-Prescribed-Cannabis-Medicines-Possession-Use-and-Driving-Guidance-for-Police.pdf)).

### 2.3 Home Office licensing — the National Cannabis Agency

- The **Home Office acts as the National Cannabis Agency, "as required by the UN Convention on the
  control of narcotics"** — the domestic implementation of 1961 Art. 23/28
  ([domestic licences guidance](https://www.gov.uk/guidance/controlled-drugs-domestic-licences)).
- Any company/organisation that **possesses, manufactures, produces or supplies** controlled drugs
  in England, Wales or Scotland needs a **domestic licence** from Drugs and Firearms Licensing
  (DFLU) — including "where you are not physically handling but are directing and/or taking
  ownership" (same source).
- Process and controls (same source; hemp guidance): online portal registration; named persons need
  valid **DBS checks** (enhanced, via the specified umbrella body, refreshed every 3 years);
  compliance visits for all first-time licensees and new sites; licences are **premises-, schedule-
  and activity-specific, non-transferable, conditional**; licensees must keep **records** (a drugs
  register; photos of storage submitted at renewal), maintain **secure storage** (safe/cabinet
  standards per Home Office security guidance), report **thefts and unaccounted losses** to DFLU,
  and follow controlled-drugs **destruction** procedures (MDR reg. 27: a
  person who must keep records may destroy a Schedule 1–4 drug only in the presence of, and as
  directed by, a person authorised by the Secretary of State or an accountable officer, with the
  date and quantity destroyed recorded and signed by that person). The hemp guidance
  states the Home Office shares information "for the prevention of the diversion of drugs" — the
  diversion-prevention duty runs through the whole regime.

### 2.4 Industrial hemp

- Home Office policy: licences may be granted for **outdoor cultivation** of cannabis with low THC
  "**of a percentage not exceeding that specified in Regulation 2(2)(a) of the Misuse of Drugs
  (Fees) Regulations 2010 (which at the time of drafting is 0.2%)**", from **approved seed
  varieties**, "for use of the **fibre and/or seed only**"
  ([hemp application guidance, v1.9](https://www.gov.uk/government/publications/industrial-hemp-licensing-guidance/industrial-hemp-licensing-application-guidance)).
  The **flowers and leaves ("green" or controlled materials) are excluded** from the hemp policy and
  must not be used; using them requires a standard controlled-drug/cannabis cultivation licence
  (same source; also [domestic licences guidance](https://www.gov.uk/guidance/controlled-drugs-domestic-licences)).
  From the 2026 growing season new hemp licences are typically valid for **6 growing seasons**
  (hemp guidance).
- Treaty hook: this maps onto 1961 **Art. 28(2)** (cultivation exclusively for industrial purposes
  — fibre and seed — outside the Convention) plus domestic residual control of the plant.

### 2.5 No general cannabis social club route in the UK

There is today **no general legal route** to an ordinary cannabis social club, collective grow, or
non-commercial distribution circle in the UK: production (s. 4), supply including gratuitous supply
(s. 4(1)(b) — "supply … to another" has no commerciality requirement), PWITS (s. 5(3)) and
cultivation (s. 6) all apply to unlicensed club models. Published Home Office licensing policy does
not establish a general member-consumption club category. `[NOTE]` This is an inference from the
offence texts plus the published licensing scope — not from a single document titled "no CSCs". It
does **not** mean that the Secretary of State lacks power to authorise a specific research pilot;
§2.6 addresses that distinct route.

*Figure 1 — the decision path as the law stands (§§2.1–2.6). A general club route does not exist; the research route runs through the licensing powers the Act already contains.*

```mermaid
flowchart TD
    A["Cultivate, produce, supply or possess cannabis in the UK"] --> B{"Under a Home Office licence or authority?<br/>(MDA s.7; MDR regs. 5, 12, 13)"}
    B -- Yes --> C["Lawful, within the terms of the licence"]
    B -- No --> D{"A CBPM: ordered by a doctor on the GMC<br/>Specialist Register (MDR 2001 reg. 16A), dispensed against it?"}
    D -- Yes --> E["Lawful since 1 November 2018<br/>(SI 2018/1055)"]
    D -- No --> F{"A bespoke, protocol-bound research<br/>authorisation under s.7 / regs. 5, 12, 13?"}
    F -- "Yes: research the real purpose, whole chain authorised,<br/>agency custody and accounting, reg. 13 premises,<br/>MHRA / HRA / REC approvals as applicable" --> G["Lawful, within the protocol<br/>(legal analysis, not an issued licence)"]
    F -- No --> H["Offence: MDA ss.4–6<br/>(s.6: any plant of the genus Cannabis)"]
    H --> I["No general route: home growing by patients,<br/>club supply or possession, a traditional-medicine exemption"]
    I --> J["Hence: club and grow features stay<br/>fail-closed in the UK until authorised (§4.3)"]
```

### 2.6 Bespoke research-pilot licensing: a possible club-node model

Primary texts: [MDA s. 7](https://www.legislation.gov.uk/ukpga/1971/38/section/7);
MDR 2001 [reg. 5](https://www.legislation.gov.uk/uksi/2001/3998/regulation/5),
[reg. 12](https://www.legislation.gov.uk/uksi/2001/3998/regulation/12),
[reg. 13](https://www.legislation.gov.uk/uksi/2001/3998/regulation/13) and
[reg. 16A](https://www.legislation.gov.uk/uksi/2001/3998/regulation/16A); ACMD,
[Consideration of barriers to research part 2](https://www.gov.uk/government/publications/consideration-of-barriers-to-research-part-2/consideration-of-barriers-to-research-part-2-schedule-1-controlled-drugs-accessible-version)
(22 December 2023).

- **Existing statutory power; no primary legislation required.** MDA s. 7(1)–(2) permits regulations
  making otherwise unlawful production, supply, possession and cultivation lawful under a licence or
  other authority issued by the Secretary of State. MDR reg. 5 implements that power for production,
  supply, offer to supply and possession; reg. 12 separately covers cultivation of any *Cannabis*
  plant. Reg. 5 is not confined to a pre-published list of research-institution types. The absence
  of a general CSC licence category therefore does not remove the power to issue a bespoke,
  conditional research authorisation.
- **Research must be the real purpose, not a label for adult-use supply.** A defensible protocol
  needs defined scientific or medical questions, endpoints, eligibility criteria, finite duration,
  quantities tied to the protocol, monitoring, evaluation and stopping rules. Ordinary members would
  need to become enrolled research participants whose receipt, possession and any permitted use fell
  within the authorisation. Open-ended supply to paying members, or continuation beyond the approved
  protocol, would not become lawful merely because the operator called it a pilot. Medical
  supervision alone supplies no MDA defence.
- **The whole chain needs authorisation.** Cultivation, harvesting, production, processing, storage,
  transport, supply, participant possession and destruction must each fall within the applicable
  licence, authority or exemption, across the relevant legal entities, premises and personnel.
  Reg. 5 also preserves lawful possession with intent to make an authorised supply: MDA s. 5(3)
  penalises possession with intent to supply **in contravention of s. 4(1)**, not possession with
  intent to make a supply that reg. 5 makes lawful. Ma could require its own licence if it directed
  supply or took ownership; record-keeping alone does not make Ma the licensee.
- **The National Cannabis Agency controls remain decisive.** Scientific purpose engages the Art.
  4(c) permission but does not disapply 1961 Arts. 28/23. Article 23 requires the agency to
  designate cultivation plots, license cultivators, and purchase and take possession of the total
  crop; it also reserves import, export, wholesale trading and stockholding to the agency. British
  practice discharges that duty through licensing and accounting: the Home Office licenses private
  cultivators and manufacturers under premises-specific conditions, records, secure storage and
  witnessed destruction, as it already does for licensed CBPM manufacturers. The robust structure is
  therefore DFLU-licensed cultivation with crop accounting and release of stock to licensed research
  sites for protocol-defined distribution. A club cannot assume that it may grow and distribute its
  own crop directly merely because its members are research participants. The precise physical
  custody, title, premises and release mechanism needs Home Office agreement and specialist treaty
  advice.
- **Club consumption and medicines controls are separate questions.** MDR reg. 13 disapplies MDA s. 8
  for cannabis smoking for research on premises approved by the Secretary of State; reg. 16A(3)
  likewise preserves that research exception to the CBPM smoking prohibition. These provisions do
  not themselves authorise production, supply or possession. If the study uses a CBPM, reg. 16A also
  requires the applicable specialist-directed special, clinical-trial investigational product or
  authorised-medicine route. Depending on the protocol, MHRA clinical-trial authorisation, HRA
  review and Research Ethics Committee approval may also be required; the ACMD review expressly
  identifies these additional approvals.
- **Treaty administration and THC controls still apply.** The UK would need to maintain Arts. 19–20
  estimates and statistical returns, licensed trade/distribution under Arts. 29–30, stock
  reconciliation, secure custody, loss reporting and diversion controls. THC remains in Schedule I
  of the 1971 Convention, so any protocol involving consumption also needs specific analysis under
  Arts. 7–9 (authorised scientific use, special licensing, supervision, records and any applicable
  prescription controls). `[NOTE]` No conclusion is made here that every proposed form of
  participant consumption, especially unsupervised home use, satisfies those provisions.
- **Home cultivation is a distinct, harder research arm.** Testing collective or home-style
  cultivation at licensed club premises is materially simpler than participants growing at home.
  Home growers and their premises would need suitable individual or class authorisation and the
  Art. 23 designated-plot and total-crop-delivery machinery would still apply. A study could
  investigate licensed home cultivation with crops returned to agency control; it could not assume
  that participants may retain, consume or redistribute their harvest.
- **Assessment.** A finite pilot with clubs acting as licensed research sites and agency-controlled
  supply nodes, participant-specific authority, appropriate medical/scientific oversight and Ma as
  control/audit infrastructure is **legally plausible under existing domestic powers**. It is not an
  established exemption, an entitlement to a licence, or a conclusion that every such design is
  treaty-compliant. Activation requires the actual licence conditions, other approvals and written
  specialist domestic/treaty advice; non-commerciality and Art. 36 personal-consumption carve-outs
  are not the basis of this route. `[NOTE]` This is legal analysis from the primary powers and
  controls above, not evidence that the Home Office has approved or proposed such a CSC pilot.

### 2.7 Proposed Liverpool case study: Chillin Rooms longitudinal socioeconomic pilot

#### 2.7.1 Case selection and current-status due diligence

The Chillin Rooms in Liverpool is a relevant proposed case study because of its long-running
community role, founder Gary Youds's harm-reduction advocacy, reported use by medical-cannabis
patients, local cultural activity and Youds's stated interest in local growing and employment.
Youds is also a material research subject in his own right: repeated imprisonment and separation
from work, family and caring roles create measurable public, household and community costs, while a
licensed role could have different economic and social effects. The study should compare those
counterfactuals rather than assume either that imprisonment has no benefit or that keeping him out
of prison has no cost. In July 2026,
[*leafie* reported](https://www.leafie.co.uk/cannabis/andy-burnham-legalise-cannabis-claims/) that
the Cannabis Trade Association had invited Youds to contribute to research on harm-reduction spaces,
and that the work was the association's own, prepared for an independent government adviser rather
than by government. Those
reports, and Youds's claims about crime reduction, jobs and local economic renewal, are
case-selection context and hypotheses to test, **not evidence of impact or legal authority**.

Current primary-source checks prevent inaccurate claims about the proposed operator:

- [Companies House records](https://find-and-update.company-information.service.gov.uk/company/15510504/filing-history)
  **THE CHILLIN ROOMS LIVERPOOL HARM REDUCTION CENTRE CIC**, company 15510504, incorporated on
  21 February 2024; Gary Roy Youds ceased to be a director on 23 May 2024; and the company was
  **dissolved by compulsory strike-off on 7 April 2026**. A [successor CIC of the same name](https://find-and-update.company-information.service.gov.uk/company/17580017),
  company 17580017, was incorporated on 13 November 2026 and is active. CIC incorporation never
  itself authorises controlled-drug activity, and the dissolved CIC cannot be the applicant. The
  successor's ownership, officers, finances, premises and capacity to contract must be verified
  before application.
- The [*Liverpool Echo* reported](https://www.liverpoolecho.co.uk/news/liverpool-news/mum-man-repeatedly-sent-prison-33857039)
  that Youds pleaded guilty to permitting the Holt Road premises to be used for smoking cannabis and
  was sentenced on 28 April 2026. Applicant entity officers and named key personnel will undergo
  enhanced DBS disclosure and DFLU fit-and-proper vetting at the point of formal application; no
  officer's conviction status is asserted here. His history is relevant to the study's
  criminal-justice and social-cost counterfactual, not presented here as a current conviction bar or
  evidence against the merits of a future licensed study.
- References here are to Youds as the founder and publicly reported operator/advocate, not a verified
  statement of his present legal ownership or office in the successor entity. `[NOTE]` Venue history
  and reported community activity draw partly on advocacy and specialist-media sources; Companies
  House supplies the former and successor entity status above; the successor's ownership, officers
  and capacity require ordinary application-time verification. No current Home Office licence, NHS
  approval or government sponsorship has been identified.

Accordingly, the proposal is a **future licensed study using a Chillin Rooms-branded or successor
site only if due diligence and approvals succeed**. It does not authorise, retrospectively validate
or collect operational data from existing unlicensed supply.

#### 2.7.1a Research and regulatory safeguards

- **Participant fees (§2.6, §2.7).** Charging participants to receive a research substance raises
  inducement, product-liability and manufacturing-standard questions under UK research governance.
  No participant is charged for anything a study supplies; any cost-recovery model requires explicit
  REC and Home Office clearance first. A **consumption-venue arm under MDR reg. 13** — participants
  using their own valid prescriptions on approved premises, no supply at all — is the lightest first
  arm and sidesteps the Schedule 1 / Art. 23 chain by construction.
- **Case record.** The
  [*Liverpool Echo*, 28 March 2026](https://www.liverpoolecho.co.uk/news/liverpool-news/citys-cannabis-martyr-whose-one-33654240)
  recorded the raid of 18 February 2026, a guilty plea to permitting the use of premises for smoking
  cannabis, and a charge of possession with intent to supply ordered to lie on file; the
  [*Liverpool Echo*, 3 May 2026](https://www.liverpoolecho.co.uk/news/liverpool-news/mum-man-repeatedly-sent-prison-33857039)
  recorded the 18-week sentence passed on 28 April 2026 and the release that followed; and
  [*Reason*, 8 August 2026](https://reason.com/2026/08/08/after-2-decades-of-raids-and-prison-stints-liverpools-cannabis-martyr-is-still-fighting-for-freedom/)
  recorded the release on 28 April, the premises reopening about a month later, and a tally of more
  than 30 arrests, 10 convictions and four prison sentences. No court listing has been checked. This
  document and its companions state no unverified charge or court date, comment on no pending case,
  and Ma does not seek to influence any proceedings. Verify against court listings at application
  time.
- **Herbal registration** (medicines law — adjacent to this document's MDA and convention
  scope; recorded for cross-reference). HMR 2012 Part 7 creates the traditional herbal
  registration: 30 years' continuous medicinal use including 15 in the UK or an approved
  country; administered externally, orally or by inhalation; traditional use established as not
  harmful (reg. 125); it is immaterial whether that use rested on an authorisation (reg. 125(6));
  a pharmacy-only classification is available (reg. 131). Cannabis fails condition A — use
  without a medical practitioner — only because it is a prescription-only controlled drug. Any
  THC-bearing preparation also requires 1971 Convention analysis (THC, Schedule I; Art. 7).
  Carried in the white paper §1.2 and §3.4 as a regulatory ask.

#### 2.7.2 Scientific objective and study questions

The objective is to estimate the **net local economic effects and social outcomes** of a licensed,
agency-controlled club-node model over time, rather than to demonstrate a predetermined benefit.
The unit of analysis is multi-level: each consenting individual, each participating organisation,
the local economy, and public/social systems. Patients, Youds, staff and growers are distinct study
cohorts, not a single club average.

The preregistered questions should be:

1. What is the net local economic effect per participant-year after leakage, displaced local
   activity, participant/compliance costs and public administration and service costs?
2. How do participants' economic security, health-related quality of life, problematic cannabis use,
   social connection, stigma, employment, education and caring responsibilities change relative to
   a credible counterfactual?
3. What are the effects on local employment and business activity, public finances, policing and
   criminal justice, health and social care, safeguarding, neighbourhood amenity and community
   cohesion?
4. Who gains, who bears costs, and are effects sustained, displaced to other areas, or concentrated
   in already advantaged groups?
5. Can the licensed agency-controlled model operate without material diversion, youth exposure,
   unaccounted stock, unmanaged adverse events or supply outside the protocol?
6. For Youds specifically, what are the comparative public, household and community costs of further
   imprisonment versus lawful participation in the licensed model, including any change in offending
   or enforcement contact rather than assuming prison days avoided?

A positive economic result must not obscure adverse health or social outcomes; economic, health and
community results should be reported separately as well as in any final net assessment. Taxes and
public spending are fiscal transfers, not automatically net social benefits, and must not be added
to local income as though they were additional value.

#### 2.7.3 Cohorts and outcome matrix

| Cohort/system | Economic measures | Social, health and safety measures |
|---|---|---|
| **Patients receiving protocol supply through the authorised Chillin Rooms site** | Net medicine expenditure and affordability; travel/time costs; earned income, hours and work participation where relevant; debt/arrears and financial resilience | Quality of life and symptoms; CUDIT-R or another prespecified problematic-use measure; adverse events; continuity and quality of supply; tobacco/other-substance use; stigma, loneliness, social participation, caring ability and criminal-justice contact |
| **Gary Youds as an embedded individual case, with separate consent** | Lawful earnings and business contribution versus lost earnings during custody; police, court, prison and supervision costs; family/caring costs and replacement care; effects on staff and the local venue | Wellbeing, family and caring relationships, community contribution, rehabilitation and subsequent justice contact; compare observed and modelled imprisonment/licensed-participation scenarios without presuming which has lower net cost |
| **Site staff, separately from Youds and with role-level reporting** | Pay, hours, job quality, income stability, skills, business viability, compliance workload and distribution of value between operator and staff | Occupational wellbeing and stress, training, safeguarding, workplace incidents, community participation and legal/regulatory burden; no staff research participation as an employment condition |
| **Growers at separately licensed locations** | Licensed income, yield and production cost, local supplier spend, wages, skills, compliance cost, survival of small/local enterprises and value retained locally versus leaked elsewhere | Occupational safety, inclusion of legacy growers, working conditions, diversion/loss, crop custody and environmental/resource effects |
| **Local residents, businesses and public/social systems** | Local value added and employment, business openings/closures and displacement, high-street activity, premises effects, net public-service costs and separately reported tax/fiscal flows | Police/court/prison contacts and costs, NHS and social-care demand, substance-use treatment, road-safety indicators, youth/safeguarding signals, complaints, neighbour experience, cohesion and perceived safety |

Youds's single-case results should not be generalised to other operators. They can nevertheless test
mechanisms and quantify costs that a club-average analysis would miss. The final protocol must choose
a small set of primary endpoints before recruitment; the matrix is a candidate measurement framework,
not permission to select whichever outcomes later look favourable. Health measurements require
appropriate clinical governance. Aggregate administrative measures need small-area and small-count
disclosure controls.

#### 2.7.4 Longitudinal and counterfactual design

- **Independent sponsorship and preregistration.** A university or other independent research body
  should own the protocol, analysis and publication. Preregister hypotheses, primary endpoints,
  follow-up, subgroup analysis, missing-data handling and stopping rules before recruitment. Youds,
  the site, growers, the CTA and Ma may inform operations but must not control results or suppress
  null/negative findings. Declare advocacy and financial conflicts.
- **Baseline and duration.** Collect pre-intervention baseline measures, then follow participants at
  regular intervals (for example baseline, 3, 6 and 12 months, then six-monthly) over a proposed
  three-to-five-year horizon, subject to licence and ethics approval. Measure entry, exit and
  attrition; do not present a short opening-period uplift as a durable local effect.
- **A real counterfactual.** Where ethical and authorised, use randomised delayed access or a
  stepped-wedge rollout; otherwise use matched eligible patients and comparison neighbourhoods,
  with difference-in-differences and sensitivity analysis. Patients must not be required to stop an
  existing prescription or other care to enter the study. Account for self-selection, changes in
  reporting after legalisation, site spillovers and concurrent local interventions.
- **Imprisonment as a measured counterfactual, not a foregone saving.** For Youds, compare observed
  baseline and follow-up justice contact with transparent scenarios for further custody and for
  lawful licensed participation. Cost police, courts, custody, supervision, lost work, business
  interruption, family/caring effects and replacement care using published unit costs and stated
  ranges, including the Ministry of Justice's
  [2024–25 prison unit-cost series](https://www.gov.uk/government/publications/prison-performance-data-2024-to-2025).
  Measure any deterrent, incapacitation or rehabilitation effects as well; never multiply a
  historical sentence length by a prison daily cost and call the result a proven saving.
- **Net rather than gross economics.** Report gross earnings and activity, then subtract imported
  inputs/leakage, displaced local activity, operating and regulatory costs, and public costs. Keep
  fiscal flows, household transfers and cannabis expenditure visible without double-counting them as
  new local value. Report distributional effects and uncertainty, not one unsupported multiplier.
- **Mixed methods.** Combine pseudonymised app events, validated repeated surveys, audited financial
  records, and lawfully available aggregate public data with interviews/focus groups across all
  cohorts and non-participant neighbours. Qualitative reports explain mechanisms but do not replace
  comparative outcome estimates.
- **Ethics and data protection.** Obtain separate informed consent for each person and data linkage;
  provide independent patient and staff channels, accessible withdrawal from research data
  collection where applicable, and no penalty for leaving the study. Health data engage UK GDPR Art.
  9 and criminal-offence data may engage Art. 10 and DPA 2018 conditions. Complete a DPIA and a
  specific assessment of the risk that records of prior illicit activity could incriminate
  participants; do not collect identifiable historical offence/supply records through Ma. Separate
  operational licence records from research datasets and predefine retention, access and disclosure.
- **Precedent, not UK authority.** Switzerland's statutory pilot framework and the
  [Weed Care](https://www.frontiersin.org/journals/psychiatry/articles/10.3389/fpsyt.2023.1139325/full)
  and [Social and Economic Consequences](https://socialscienceregistry.org/trials/14517) trials
  provide useful scientific designs: regulated access versus a waiting-list/current-market
  comparison, repeated follow-up and measures of labour-market, criminal, educational and
  consumption outcomes. Their statutory basis does not itself authorise a UK trial or prove treaty
  compliance; it supports the genuineness and feasibility of the research questions when adapted to
  UK licensing and ethics requirements.

---

## §3 Cannabis social club models — Spain (grey zone) vs Germany (codified licence)

### 3.1 Spain: the grey-zone CSC

Sources: [Marks, "Defining 'Personal Consumption' in Drug Legislation and Spanish Cannabis Clubs",
ICLQ 2019](https://www.cambridge.org/core/journals/international-and-comparative-law-quarterly/article/defining-personal-consumption-in-drug-legislation-and-spanish-cannabis-clubs/0D2BEE9038668D9215F6CD21AEF2C184);
[EMCDDA/EUDA, *Cannabis legislation in Europe* (2017)](https://www.euda.europa.eu/system/files/publications/4135/TD0217210ENN.pdf);
[Pannagh case history (club-authored, cross-checked against the judgments it cites)](https://pannagh.org/pannagh-history-and-legacy-cannabis-social-club);
[jurisprudence survey (iJESPoL, 2024)](https://www.ijespol.es/wp-content/uploads/2024/05/27.-ASOCIACIONES-DE-CONSUMIDORES-DE-CANNABIS.-REGULACION-LEGAL-Y-JURISPRUDENCIA.pdf);
[TNI on the Constitutional Court decisions](https://www.tni.org/en/article/the-new-decisions-of-the-constitutional-court-the-end-of-cannabis-tolerance-in-spain?translation=es);
[Plan Nacional sobre Drogas, FEAD 2022 report](https://pnsd.sanidad.gob.es/noticiasEventos/actualidad/2023_Actualidadnoticias/pdf/20230927_FEAD_Memoria2022_Digital.pdf).

- **Legal baseline.** Private consumption and possession for personal use are **not criminal
  offences** in Spain (public consumption/possession is an administrative infraction); drug
  trafficking-type conduct is criminalised by **Arts. 368 ff. of the Criminal Code** (offences
  against public health). Case law developed a "**shared consumption**" (*consumo compartido*)
  doctrine: non-trafficking shared use among a closed circle of dependent users, in private, for
  immediate consumption, is outside Art. 368 (Marks 2019; Pannagh history).
- **CSC model as built.** Registered **non-profit associations** of previously identified **adult
  consumers**, collective cultivation planned against **per-member consumption forecasts**,
  proportional distribution, **closed circle**, internal controls: membership register, distribution
  records, quantity limits (Pannagh: ~**2 g/day** per member, ~300 members at the 2011 raid), no
  profit, no diffusion to third parties (Pannagh history; EMCDDA 2017). The model rests on the
  syllogism the EMCDDA states and immediately questions: "if one person will not be prosecuted for
  cultivating one cannabis plant in private for his own use, then 20 people should not be prosecuted
  for cultivating 20 plants together in private" — "establishing what constitutes 'shared'
  production … is problematic" ([EMCDDA 2017](https://www.euda.europa.eu/system/files/publications/4135/TD0217210ENN.pdf)).
- **The Supreme Court "CSC cycle" (2015–2018).**
  - **STS 484/2015 (Ebers)**, plenary: shared-consumption doctrine applies only to *small groups*,
    closed place, small quantities, immediate consumption; an organised association with open
    admission and systematic cultivation creates a **risk of diffusion to third parties** and is
    criminally typical under Art. 368 even without profit motive (Pannagh history, citing the
    judgment; iJESPoL survey).
  - **STS 596/2015 (Three Monkeys)** and **STS 788/2015 (Pannagh, 9 Dec 2015)**: convictions on the
    Ebers framework (Pannagh: president and secretary 1 year 8 months; €250,000 fines).
  - **Constitutional Court**: **STC 146/2017 (14 Dec 2017)** granted amparo to the Ebers defendants;
    **STC 37/2018 (23 Apr 2018)** annulled the Pannagh conviction (right of defence — conviction on
    appeal without hearing the accused). On remand, **STS 352/2018 (12 Jul 2018)** acquitted the
    Pannagh leaders on **invincible error of law** (official registration, prior acquittals and the
    2007 judicial return of 17 kg, institutional participation) — while **reiterating** that the
    large-CSC model is in principle criminally typical (Pannagh history; PNSD/FEAD 2022).
  - Aftermath: doctrinal literature records a post-2015 curtailment of the clubs' jurisprudential
    basis and continued prosecutorial pressure
    ([Alvarez-Roldán 2026, *Contention legality…*](https://www.sciencedirect.com/science/article/pii/S0955395926000575)).
- **Regional statutes annulled.** **Navarra, Ley Foral 24/2014** (2 Dec 2014, regulating cannabis
  user collectives) and **Catalonia, Ley 13/2017** (6 Jul 2017, cannabis consumer associations) were
  both declared unconstitutional and void for invading the state's exclusive competence over
  criminal law: Navarra's by **STC 144/2017 (14 Dec 2017)**
  ([BOE-A-2018-606](https://www.boe.es/buscar/doc.php?id=BOE-A-2018-606)); Catalonia's by
  **STC 100/2018 (19 Sep 2018)** ([BOE-A-2018-13998](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2018-13998);
  [Iustel](https://www.iustel.com/diario_del_derecho/noticia.asp?ref_iustel=1181095)).
  STC 29/2018 (8 Mar 2018) concerned the **Basque** law (Ley 1/2016, art. 83), not Navarra, as STC
  100/2018 itself records; STC 146/2017, of the same date as the Navarra judgment, is the Ebers
  amparo.
- **Status today:** CSCs persist in a grey zone — not legalised, tolerated unevenly by region and
  prosecutor, viable only as small, closed, forecast-based, non-profit associations; stable
  regulation requires state-level reform (Pannagh history conclusion; TNI).

### 3.2 Germany: the 2024 KCanG Anbauvereinigungen (codified licence regime)

Primary text: [Konsumcannabisgesetz (KCanG) of 27 March 2024 (BGBl. 2024 I Nr. 109), as amended by
Art. 1 G of 20 June 2024, gesetze-im-internet.de](https://www.gesetze-im-internet.de/kcang/) —
general prohibition/possession/home-grow in force **1 April 2024**, the club provisions (§§ 11 ff.)
in force **1 July 2024** (KCanG commencement footnote, Art. 15). Section pages are cited individually
below.

- **Baseline legality for adults (18+).** General prohibition of all handling (§ 2(1)) with
  exceptions (§ 2(3)): possession of **up to 25 g** in public (§ 3(1)); at home, **up to 50 g**
  dried **and up to three living plants** (§ 3(2)); **private home cultivation of max 3 plants at
  once** at one's residence, no distribution to third parties (§ 9); protection of cannabis and
  propagation material against access by third parties, especially minors (§ 10). Consumption bans
  (§ 5): near minors; within **sight (≈100 m) of schools, playgrounds, child/youth facilities,
  public sports facilities**; pedestrian zones 07:00–20:00; and **within club premises and their
  sight** — i.e. **no on-site consumption at clubs**. **Total advertising and sponsoring ban** for
  cannabis and for clubs (§ 6; definitions § 1).
- **Clubs ("Anbauvereinigungen").** Definition (§ 1 Nr. 13): **registered non-economic associations
  or registered cooperatives** whose **exclusive purpose** is communal non-commercial
  self-cultivation, distribution to members for own consumption, distribution of propagation
  material, and member information on addiction prevention/counselling.
  - **Licence (§§ 11–15):** communal cultivation + distribution requires an authority licence
    (§ 11(1)); application must include criminal-register certificates for all officers, estimated
    member count, site, cultivation areas, expected annual quantities by marihuana/hashish, security
    measures, a named **prevention officer** (Präventionsbeauftragter) and a **health- and
    youth-protection concept** (§ 11(4)); licence limited to the **quantities needed to cover
    members' own demand**, adjusted to membership (§ 13(3)); **max duration 7 years** (§ 14);
    revocable for e.g. repeated quantity breaches or repeated >10% THC distribution to 18–21s
    (§ 15(1)).
  - **Membership (§ 16):** **18+ only**; **max 500 members**; **one club only** per person (written
    self-declaration, **kept 3 years**); proof of **German residence or habitual abode** via official
    photo ID; duty to report residence changes; minimum membership duration of **3 months** in the
    statutes; officers must themselves be members.
  - **Distribution caps (§ 19):** only self-grown cannabis, in pure form as marihuana or hashish;
    hand-to-hand **within the fenced premises**, member-to-member, with **age and membership
    verified at every distribution** via membership card plus official photo ID (§ 19(1)–(2));
    per member 21+: **≤25 g/day, ≤50 g/month**; per member 18–21: **≤25 g/day, ≤30 g/month, and
    ≤10% THC** (§ 19(3)); no onward distribution to third parties; **no shipping or delivery**
    (§ 19(4)).
  - **Propagation material (§ 20):** only material from the club's own cultivation; to members, to
    other 18+ German-resident non-members for home growing, or to other clubs; **max 7 seeds or 5
    cuttings (or 5 combined) per person per month**; ID-checked; no shipping of cuttings.
  - **Health/youth protection (§§ 21, 23):** no cannabis mixed with tobacco/nicotine/food; **neutral
    packaging** with mandatory info slip (weight, harvest date, best-before, strain, average THC/CBD
    %, health notices); evidence-based counselling information at every distribution; minors barred
    from premises; no advertising-style signage; cultivation areas shielded from outside view;
    mandatory prevention officer with certified training; mandatory written health- and
    youth-protection concept.
  - **Security & transport (§ 22):** cannabis/propagation material protected against unauthorised
    access (fencing, burglar-resistant doors/windows); storage only within the licensed premises;
    inter-site transports >25 g capped at 1/12 of the annual licensed quantity, pre-notified to the
    authority, with transport certificate.
  - **Siting (§ 12(1) Nr. 6):** licence **refused** if the premises lie within **200 m of the
    entrance of schools, child/youth facilities or playgrounds**, are not secured per § 22, or are
    visible from outside per § 23(3).
  - **Non-profit & cost recovery (§§ 24–25):** membership fees set in the statutes to fulfil the
    exclusive purpose; distribution of propagation material to other clubs/non-members must charge
    **cost price only** (Selbstkostendeckung); for cooperatives, profits go to statutory reserves,
    not members (§ 12(1) Nr. 5 lit. e).
  - **Quality & destruction (§§ 17–18):** good-practice cultivation; maximum levels for pesticides,
    contaminants etc. by ordinance; regular sampling/testing; **non-distributable cannabis and
    propagation material must be destroyed without delay** (§ 18(3)) — including anything exceeding
    the licensed annual quantities (§ 18(4) Nr. 3).
  - **Documentation & supervision (§ 26):** continuous records for traceability: sources of
    propagation material; quantities on premises; quantities cultivated; **quantities destroyed**;
    **per-member distribution log (name, birth year, grams, average THC %, date)**; transport logs.
    Records **kept 5 years**, transmitted electronically to the authority on demand; **anonymised
    annual data transmission by 31 January** for statutory evaluation (§ 43); annual quantity report
    (cultivated / distributed / destroyed / in stock, by strain and average THC/CBD); duty to report
    suspected health risks **and suspected loss or unauthorised distribution without delay**
    (§ 26(4)–(5)).

### 3.3 Comparison table

| Control axis | Spain (grey-zone CSC) | Germany (KCanG Anbauvereinigung) |
|---|---|---|
| Legal basis | None specific — criminal-law doctrine ("shared consumption", Arts. 368 ff. CP) + association law; regional statutes annulled (STC 144/2017, STC 100/2018) | Codified federal licence regime (KCanG §§ 11–30), in force 1 Jul 2024 |
| Status | Tolerated, uneven; large/open clubs criminally typical since STS 484/2015 | Lawful with authority licence |
| Membership | Closed circle of adult consumers, sponsor-based admission (Pannagh practice) | 18+, German residence/habitual abode, ≤500 members, one club only, 3-month minimum, ID proof, self-declaration kept 3 years |
| Quantity caps | Practice-based (Pannagh ≈2 g/day; consumption forecasts) | Statutory: ≤25 g/day, ≤50 g/month (21+); ≤30 g/month + ≤10% THC (18–21) |
| Home growing | Small-scale personal cultivation not criminal (private use doctrine) | Explicitly lawful: 3 plants, 50 g at home (§§ 3, 9) |
| On-site consumption | Practised in clubs (private premises doctrine) | **Banned** (§ 5(2) Nr. 6) |
| Advertising | No explicit ban (association-law silence) | **Total ban** incl. sponsoring and signage (§§ 1, 6, 23(2)) |
| Profit | Non-profit by doctrine; cost-recovery fees (Pannagh practice) | Non-economic entity; cost-recovery only (§§ 1 Nr. 13, 24, 25) |
| Records | Voluntary internal registers (membership book, distribution records) | Mandatory: per-member distribution log, destruction log, transport log; 5-year retention; annual anonymised reports; on-demand electronic transmission (§ 26) |
| Excess/non-compliant product | No rule | Immediate destruction (§ 18(3)) |
| Siting/youth rules | None codified | 200 m school/youth/playground distance; minors barred; prevention officer; protection concept (§§ 12, 23) |
| Regulator oversight | None (post-hoc criminal control only) | Licence application, compliance visits, revocation (§§ 11–15, 27–29) |

---

## §4 Control catalogue — mapping treaty/legal control concepts onto Ma App capabilities

Ma's existing, shipping capabilities relevant here (per the v2.0.0 App Store submission pack and
project architecture): **Yoti government-ID age/identity verification** gating a `verified` role;
a **role/permission system** (`verified`, `pro`, moderation/admin roles); **fail-closed feature
flags** (`feature-flags.manifest.json`, per-jurisdiction flips); **channel-based community**
(discussion/broadcast channels) with report/block and a **24h moderation SLA**; Firestore-backed
data with Effect-first services, `idempotencyKey` mutations, and `Effect.withSpan` observability.

The catalogue below is expressed as *control capabilities*, each traceable to a legal control
concept from §§1–3. None of the distribution-side items is lawful to enable for ordinary UK CSC
activity without specific authority (§§2.5–2.6); see the phasing in §4.3.

### 4.1 Catalogue

| # | Control capability | Legal anchor | Ma building blocks |
|---|---|---|---|
| C1 | **Tiered identity/age verification**: anonymous-posting tier → adult tier (18+) → verified-identity tier (government ID) | KCanG § 16(1), (4) (18+, ID proof); § 19(2) (ID check at every distribution); UK/Ma existing Yoti gate; UN conventions' licensing of "persons" (Arts. 29–30) | Yoti IDV (already shipping, gates media sharing); `verified` role; document-check expiry tracking |
| C2 | **Age-tiered limits**: 18–21 members get lower quantity caps and THC ceiling (≤10%) | KCanG § 19(3) | Age-band attribute from Yoti (date-of-birth claim, not document copies); ledger enforcement (C4); product metadata with THC% |
| C3 | **Residency verification**: membership conditioned on residence/habitual abode in the jurisdiction; loss of residence ends membership | KCanG § 16(4)–(5) (residence proof, change reporting, statutes); Spain's closed-circle practice | Yoti address/residency claim where supported; periodic re-attestation; residency flag per club membership |
| C4 | **Per-member quantity ledger** with hard daily/monthly caps (25 g/day, 50 g/month 21+; 30 g/month 18–21) | KCanG § 19(3); § 13(3) (annual licence quantities sized to member demand); UN Arts. 19–20 logic (quantities accounted) | Firestore ledger collection; server-enforced cap checks on every distribution event; `idempotencyKey` on every distribution mutation |
| C5 | **Home-grower plant-count tracking** (≤3 plants; grow journal; harvest weight vs possession cap 50 g at home) | KCanG §§ 3(2), 9; UN Art. 28 cultivation control (plot/licence analogy) | Grow-journal module (flag-gated); plant lifecycle states; harvest declaration; cap reconciliation |
| C6 | **Distribution logging**: per-event record (member, grams, avg THC%, date, officer), member-to-member handover only, no shipping | KCanG § 19(1)–(2), (4), § 26(1) Nr. 5; MDR record-keeping analogue (regs. 19–20); UN Art. 30 licensing of distribution | Distribution-event entity; dual-confirmation (officer + member); no-mail-order constraint enforced by design (no address/checkout flow) |
| C7 | **Membership registry**: one-club-only self-declaration (retained 3 years), member count cap (≤500), minimum membership duration (3 months), officer-must-be-member rule | KCanG § 16(2)–(6) | Club-membership entity with unique-(user → club) constraint; capacity gate; cooling-in period; role check for officers |
| C8 | **Non-profit accounting transparency**: cost-recovery-only pricing; member-visible fee/cost statements; no profit distribution | KCanG §§ 24–25; § 1 Nr. 13; § 12(1) Nr. 5 lit. e; Spain's non-profit doctrine | Club finance ledger; per-member cost-share computation; published monthly statement in club channel |
| C9 | **Advertising-restriction moderation**: no promotion of cannabis or clubs in public channels; club presence non-promotional only | KCanG § 6, § 23(2); Apple guideline 1.4.3 context | Existing report/block + 24h SLA moderation; keyword/policy classifiers in review queue; club channels restricted to members (closed channels) |
| C10 | **Audit trail & regulator-ready exports**: immutable event log; 5-year retention; annual anonymised aggregate report (quantities cultivated/distributed/destroyed/in stock, by strain, avg THC/CBD); on-demand electronic transmission to authority | KCanG § 26(1)–(3); UN Arts. 19–20 (estimates/returns as the state-level analogue) | Append-only event log per club; scheduled anonymised aggregation job; signed CSV/JSON export with `Effect.withSpan` observability |
| C11 | **Excess/non-compliant destruction workflow**: destruction events logged with witness/second-officer attestation | KCanG § 18(3)–(4), § 26(1) Nr. 4; MDR destruction rules (regs. 26–27); UK licensee destruction procedures | Destruction-event entity with dual sign-off; stock reconciliation against licence quantities |
| C12 | **Security & diversion alerting**: suspected loss/unauthorised distribution reported immediately; theft/loss workflow | KCanG § 26(5); UK Home Office thefts-and-losses reporting (DFLU) | Incident-report flow routed to club officers + Ma trust & safety; authority-notification template per jurisdiction |
| C13 | **Role separation**: club officers (licence-holders' representatives, prevention officer) vs members; officer reliability gating | KCanG § 11(4) (officer certificates, prevention officer), § 12 (reliability), § 16(6) | Ma roles: `club_officer`, `club_prevention_officer`, `club_member`; officer onboarding checklist incl. background-check evidence upload |
| C14 | **Jurisdiction gating**: every club/grow feature behind per-country (and per-state/region) fail-closed flags, default OFF | Treaty variability (§1.4, §5); UK prohibition (§2.5); Spain regional variance (§3.1) | Existing feature-flag infrastructure (`feature-flags.manifest.json`, remote-config wiring); residency + flag double-gate (flag ON **and** verified residence) |
| C15 | **GDPR special-category handling**: club membership and patient status are health-adjacent special-category data (Art. 9 GDPR); minimisation, purpose limitation, retention limits, encryption, right to erasure balanced against statutory retention (5-year distribution logs) | GDPR Arts. 5, 6, 9, 17, 32 ([EUR-Lex 32016R0679](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32016R0679)); KCanG § 26(2) anonymisation precedent | Store IDV *attestations*, not documents; pseudonymised member IDs in ledgers; retention schedule per data class; annual anonymised export (C10) doubles as minimisation control; DPIA per jurisdiction before flag-on |
| C16 | **Youth-protection & prevention surfaces**: in-app prevention content, named prevention-officer contact, consumption-risk notices at distribution | KCanG §§ 7, 21(3), 23; UN Art. 38 (treatment/prevention) | Club prevention hub (closed channel); mandatory info card render at distribution confirmation |
| C17 | **Longitudinal research participation and consent**: distinct patient/operator/staff/grower cohorts; versioned protocol and consent; baseline and follow-up waves; withdrawal and cohort-specific access | UK research-ethics approvals; UK GDPR Arts. 9–10 and DPA 2018 where health/offence data are used; §2.7 | Pseudonymous study IDs; protocol/consent registry; scheduled survey waves; separation of staff participation from employment; independent-researcher access; no identifiable historical offence/supply records |
| C18 | **Net local socioeconomic measurement**: repeated individual outcomes plus local economic and public-system costs, with comparison groups and no gross-benefit-only reporting | §2.7 scientific objectives; preregistered independent protocol | Versioned outcome schemas; consented financial/public-data linkage metadata; operational/research dataset separation; small-cell suppression; reproducible de-identified exports covering costs, null and negative outcomes |

### 4.2 Data notes (GDPR)

- **Special category:** a CSC membership list is, in substance, a register of cannabis consumers —
  health-adjacent data under Art. 9 GDPR; a medical-patient club doubly so. Lawful basis must be
  explicit consent (Art. 9(2)(a)) or another Art. 9 gateway assessed per jurisdiction; no Ma-side
  use of these data for advertising or profiling.
- **Minimisation:** Yoti returns attribute attestations (18+, residency, name for registry); Ma
  should persist the *attestation and its expiry*, not the document image. Distribution ledgers
  record pseudonymised member IDs; the name-to-ID mapping lives in the club registry (C7), matching
  the KCanG pattern of identified members but anonymised *reports* (§ 26(2)).
- **Retention conflict:** statutory distribution-log retention (Germany: 5 years, § 26(2)) collides
  with erasure requests (Art. 17(3)(b) legal-obligation override applies but must be scoped).
  Account deletion (already shipping for Apple 5.1.1(v)) must therefore cascade differently for
  club jurisdictions: identity/payment data erased, statutory ledgers retained but pseudonymised.
- **Transfers:** club data must stay in-region; no US-subprocessor exposure for club ledgers without
  a transfer assessment.

### 4.3 Phased implementation view

- **Phase 0 — UK-legal today without a bespoke research authorisation (medical scope, no new law
  needed):** everything Ma already ships (Yoti-gated verified community, channels, moderation SLA)
  plus C15/C16 hygiene: DPIA for the verified-patient population, prevention-content surface. No
  cultivation, distribution or operational club ledgers for ordinary UK CSC activity — **prohibited
  without specific authority (§§2.5–2.6)**.
- **Phase 1 — flag-gated jurisdiction infrastructure (build dark, default OFF everywhere):**
  club/membership entities (C7), officer roles (C13), quantity ledger (C4), distribution events
  (C6), audit log + anonymised export (C10), residency checks (C3), jurisdiction flags (C14).
  Build-time cost is independent of any single legalisation decision; activation requires a
  jurisdiction pack (caps, retention, distances, reporting format) + legal sign-off + DPIA.
- **Phase 2a — UK bespoke research pilot (only after actual authorisation):** a protocol-specific
  pack derived from the issued licences, approved premises and research approvals, not copied from
  Germany's general club limits. Enrolled-participant status, authorised activities and sites,
  agency stock/crop custody, protocol quantities and dates, destruction and returns must be enforced
  as hard gates. Ma remains a record-keeping/control provider unless separately licensed for another
  role. No research label, medical supervision or Home Office engagement alone permits activation
  (§2.6). The proposed Chillin Rooms/Liverpool implementation additionally requires a verified
  successor legal entity, independent research governance and the longitudinal/net-socioeconomic
  controls in C17/C18 and §2.7, including Youds's imprisonment-versus-licensed-participation
  counterfactual.
- **Phase 2b — Germany-shaped pilot (only jurisdiction analysed with a codified general club
  regime):** age-tiered caps (C2), destruction workflow (C11), diversion alerting (C12), § 26-format
  exports. Note: the KCanG licence attaches to the **club and its premises**, not to a software
  vendor — Ma's position is *record-keeping vendor for a licensed club*, and the app's distribution
  features should only mirror, never substitute, the in-person handover the law requires (§ 19(2)).
- **Phase 3 — Spain-shaped grey-zone support (risky, not recommended without counsel):**
  Spain has no statutory hooks; any tooling there supports entities whose legal status is
  prosecutor-dependent (§3.1). If ever pursued: forecast-based planning, closed-circle membership,
  ~2 g/day per-member ceilings, strict non-profit records — the Pannagh doctrine's factual matrix.
- **Hard invariants regardless of phase:** no in-app sale, payment, shipping or delivery of cannabis
  (KCanG § 19(4); Apple 1.4.3; UK ss. 4–6); no public promotional content (C9); no feature visible
  in a jurisdiction whose flag is OFF (house fail-closed rule).

---

## §5 Legal-risk and treaty-compliance discussion

1. **The treaty baseline is prohibitionist, with medical carve-outs.** The controlling obligations
   for cannabis are 1961 Art. 4(c) (limit exclusively to medical/scientific purposes), Art. 28(1)
   (Art. 23 agency machinery for any permitted cultivation), Arts. 19–20 (estimates/returns),
   Arts. 29–30 (manufacture/trade licensing) and Art. 36 (penalisation with carve-outs). The 1971
   Convention controls THC itself (Schedule I; Arts. 5, 7–9, 22). The 2020 Schedule IV deletion
   changed the *medical* framing only; cannabis remains in Schedule I with the full control stack
   (§1.3).
2. **The fault line is Art. 4(c) vs Art. 36.** The INCB reads Art. 4(c) as banning any legalised
   non-medical supply/use, full stop; reform states read the conventions as obliging *penal and
   licensing control of a prohibited market*, not criminalisation of personal use, and locate adult
   use inside Art. 36's carve-outs plus 1988 Art. 3(2). This is genuinely unresolved treaty law:
   `[CONTESTED]`. The INCB has dialogue and attention-calling powers (Art. 14) but no coercive
   enforcement; state practice (Uruguay 2013, Canada 2018, Malta 2021, Germany 2024) has moved
   ahead of the Board's reading without formal consequence.
3. **Germany's position is the most elaborate "within-the-letter" defence yet.** It leans on
   personal-consumption decriminalisation, non-commerciality, closed membership, retained criminal
   import/export, and the EU Framework Decision's Art. 2(2) personal-consumption clause; it also
   dropped commercial retail pilots. Even sympathetic analysis (Bundestag WD EU-6-3000-024/23)
   concedes the personal-consumption clause's reach to *associative cultivation* is uncertain and
   ultimately for the CJEU; critics (Wegener opinion for Bavaria; INCB) hold club distribution
   breaches Art. 4(c)/Art. 30 regardless. `[CONTESTED]`
4. **Spain shows the cost of building on doctrine alone.** No statute, no licence, no registry —
   the "closed circle" case law gave clubs a decade of tolerance and then retracted it for any club
   at scale (STS 484/2015 line); regional parliaments could not fill the gap (criminal competence is
   state-level). For app design the lesson is: **grey-zone jurisdictions get no distribution
   features** — the app's records could become prosecution exhibits (note KCanG § 26(5) even gives
   German club officers a privilege against self-incrimination on loss reports, a deliberate
   mitigation of exactly this tension).
5. **The ordinary UK prohibition is unambiguous; bespoke research authority is a separate question.**
   Class B; ss. 4–6 cover every unlicensed CSC act (production, supply without any commerciality
   requirement, PWITS, cultivation of any cannabis plant); the 2018 CBPM rescheduling created a
   *prescription route*, not a general club-supply route. Any unauthorised Ma club/distribution
   feature visible in the UK would risk assisting offences under s. 4 (being "concerned in"
   supply/production) — hence Phase 0/1 gating (§4.3). MDA s. 7 and MDR regs. 5/12/13 nevertheless
   support the finite research-pilot model in §2.6; its legality depends on the actual authority and
   treaty controls, not on the CSC form or non-commerciality. `[NOTE]` The "concerned in" exposure
   and research-pilot assessment are legal analysis, not verified against a specific prosecution of
   a software platform or an issued UK CSC research licence.
6. **Treaty-compliant medical and scientific programmes are the safe harbour.** INCB confirms
   medical programmes observing Art. 28/23 controls (licensing, national agency, estimates) comply
   ([E/INCB/2022/1 para. 19](https://unis.unvienna.org/unis/uploads/documents/2023-INCB/INCB_annual_report-English.pdf));
   the UK's Schedule 2 CBPM regime plus Home Office-as-agency is exactly this pattern. Ma's current
   medical-patient community scope sits comfortably here. A genuine scientific pilot must satisfy
   the same agency machinery and the 1971 Convention controls; the domestic licence alone is not
   proof of treaty compliance.
7. **Platform-level risks beyond drug law:** Apple guideline 1.4.3 (cannabis commerce only from
   licensed legal entities, geo-restricted — Ma sells no cannabis and must keep it so); app-store
   age-rating (18+) consistency with C1/C2 tiers; GDPR special-category exposure (C15); and
   intermediary-liability regimes for facilitating unlawful supply in prohibition jurisdictions.
8. **Source limitations** (also collected in the Appendix):
   - INCB 2023 report Germany passage — verified via French UNIS text + secondary, not the English
     paragraph text. `[FLAG]`
   - German Begründung section V — summarised from quoted passages + Bundestag research services,
     not read end-to-end. `[FLAG]`
   - Navarra Ley Foral 24/2014 annulment judgment number — STC 144/2017 of 14 Dec 2017
     (BOE-A-2018-606). STC 29/2018 concerns the Basque law, not Navarra.
   - MDR 2001 per-regulation detail — reg. 27 requires destruction in the presence of a person
     authorised by the Secretary of State or an accountable officer, with the date and quantity
     recorded and signed by that person. Register formats (regs. 19–20) remain verified to
     schedule-heading level only. `[FLAG]`
   - UK "no general CSC route" (§2.5) and "concerned in" platform exposure (§5.5) — legal analysis
     inferred from primary offence/licensing texts, not quoted rules. `[NOTE]`
   - UK bespoke research-pilot model (§2.6) — statutory powers and controls verified against primary
     texts; feasibility of a club-node design and its treaty implementation remains legal analysis,
     not an issued licence, published Home Office policy or counsel's opinion. `[NOTE]`
   - Chillin Rooms case and study design (§2.7) — entity history and successor registration verified
     at Companies House; the court reporting is limited to the cited public sources (§2.7.1a);
     community claims come partly from advocacy/specialist media and remain hypotheses; the
     successor's ownership, officers and capacity require ordinary application-time verification. No
     court listing, current licence or government sponsorship verified. `[NOTE]`
   - Pannagh operational details (2 g/day, ~300 members) — club-authored history cross-checked
     against the judgments it cites, not the judgment PDFs themselves. `[FLAG]`

---

## Sources appendix

**UN treaties and bodies**
- Single Convention on Narcotic Drugs, 1961, as amended by the 1972 Protocol — official text:
  <https://www.unodc.org/pdf/convention_1961_en.pdf>; verbatim mirror:
  <https://en.wikisource.org/wiki/Single_Convention_on_Narcotic_Drugs>
- Convention on Psychotropic Substances, 1971 — official text:
  <https://www.unodc.org/pdf/convention_1971_en.pdf>; verbatim mirror:
  <https://en.wikisource.org/wiki/Convention_on_Psychotropic_Substances>
- CND 2 Dec 2020 vote (27–25–1; Schedule IV deletion; Schedule I retained):
  <https://www.drugsandalcohol.ie/38869/>;
  <https://www.mha.gov.sg/media-room/newsroom/the-singapore-government-s-position-on-the-recommendations-of-the-world-health-organisation-expert-committee-on-drug-dependence-on-cannabis-and-cannabis-related-substances-voted-on-at-the-reconvened-63rd-session-of-the-commission-on-narcotic-drugs/>;
  tally cross-check: <https://en.wikipedia.org/wiki/Removal_of_cannabis_and_cannabis_resin_from_Schedule_IV_of_the_Single_Convention_on_narcotic_drugs,_1961>
- INCB Report for 2022 (E/INCB/2022/1), ch. I (cannabis legalisation trend; foreword;
  paras. 16–27):
  <https://unis.unvienna.org/unis/uploads/documents/2023-INCB/INCB_annual_report-English.pdf>
- INCB Report for 2023 (Germany paras., French text):
  <https://unis.unvienna.org/unis/uploads/documents/2024-INCB/2325540F_INCB_Annual_Report.pdf>;
  secondary summary: <https://abq.news/2024/03/un-board-says-legalization-breaks-treaties/>
- INCB–Uruguay: <https://unis.unvienna.org/unis/en/pressrels/2013/unisnar1186.html>;
  <https://unis.unvienna.org/unis/en/pressrels/2021/unisnar1429.html>
- INCB position commentary: <https://www.tni.org/en/article/willful-blindness-incb-can-find-nothing-good-to-say-on-cannabis-legalisation>;
  <https://uncav-vienna.org/?p=17853>;
  <https://www.tni.org/en/publication/the-incb-and-cannabis>

**UK legislation and guidance**
- Misuse of Drugs Act 1971: <https://www.legislation.gov.uk/ukpga/1971/38> — s. 4:
  <https://www.legislation.gov.uk/ukpga/1971/38/section/4>; s. 5:
  <https://www.legislation.gov.uk/ukpga/1971/38/section/5>; s. 6:
  <https://www.legislation.gov.uk/ukpga/1971/38/section/6>; s. 7:
  <https://www.legislation.gov.uk/ukpga/1971/38/section/7>; Sch. 2 (Class B):
  <https://www.legislation.gov.uk/ukpga/1971/38/schedule/2>
- Misuse of Drugs Regulations 2001 (SI 2001/3998): reg. 5 (licensed production/supply/possession):
  <https://www.legislation.gov.uk/uksi/2001/3998/regulation/5>; reg. 12 (cultivation):
  <https://www.legislation.gov.uk/uksi/2001/3998/regulation/12>; reg. 13 (research premises):
  <https://www.legislation.gov.uk/uksi/2001/3998/regulation/13>; reg. 16A (CBPM ordering/supply):
  <https://www.legislation.gov.uk/uksi/2001/3998/regulation/16A>; Sch. 1 as made:
  <https://www.legislation.gov.uk/uksi/2001/3998/schedule/1/made>
- SI 2018/1055 (CBPMs to Schedule 2; reg. 16A specialist prescribing; smoking ban with research
  exception): <https://www.legislation.gov.uk/uksi/2018/1055/made/data.xml>
- ACMD, Consideration of barriers to research part 2: Schedule 1 controlled drugs (22 Dec 2023;
  Home Office licensing and MHRA/HRA/REC approvals):
  <https://www.gov.uk/government/publications/consideration-of-barriers-to-research-part-2/consideration-of-barriers-to-research-part-2-schedule-1-controlled-drugs-accessible-version>
- Home Office, Controlled drugs: domestic licences (National Cannabis Agency; CBPM licensing;
  s. 6 cultivation; thefts/losses): <https://www.gov.uk/guidance/controlled-drugs-domestic-licences>
- Home Office, Industrial hemp licensing application guidance (v1.9, Dec 2025; 0.2% THC; outdoor;
  fibre/seed only; flowers/leaves excluded; 6-season licences):
  <https://www.gov.uk/government/publications/industrial-hemp-licensing-guidance/industrial-hemp-licensing-application-guidance>
- Home Office Circular 018/2018 (rescheduling), hosted copy:
  <https://www.cicouncil.org.uk/app/uploads/2023/11/CIC23_04.2-Prescribed-Cannabis-Medicines-Possession-Use-and-Driving-Guidance-for-Police.pdf>

**Chillin Rooms, socioeconomic evaluation and research-pilot precedents**
- Companies House, THE CHILLIN ROOMS LIVERPOOL HARM REDUCTION CENTRE CIC (15510504), filing history
  (incorporation, officer changes, compulsory strike-off and dissolution):
  <https://find-and-update.company-information.service.gov.uk/company/15510504/filing-history>
- Companies House, THE CHILLIN ROOMS LIVERPOOL HARM REDUCTION CENTRE CIC (17580017), active successor
  CIC incorporated on 13 November 2026:
  <https://find-and-update.company-information.service.gov.uk/company/17580017>
- Liverpool Echo, "Cannabis cafe man jailed for a year" — the 2006 sentencing, Judge Brian Lewis's
  remarks, the 2005 conditional discharge (24 Apr 2006):
  <https://www.liverpoolecho.co.uk/news/liverpool-news/cannabis-cafe-man-jailed-year-3520129>
- Daily Mirror, the nine-month sentence in 2017, cleared of being a dealer, "a painful and incurable
  illness" (12 Jan 2017): <https://www.mirror.co.uk/news/uk-news/sympathy-very-polite-dad-two-9607498>
- Liverpool Echo, the 3 March 2019 raid, 202 plants, the 12-month community order of February 2020
  (28 Feb 2020): <https://www.liverpoolecho.co.uk/news/liverpool-news/cheers-court-ex-cannabis-cafe-17835415>
- Weed World, club history from the 2002 conference to the 2023 sentence (2023; specialist media):
  <https://www.weedworld.co.uk/blog/post/Exploring-One-Mans-Fight-to-Open-Liverpools-First-Private-Cannabis-Coffeeshop>
- The Lead, the February 2023 sentencing and the oil run to the West Midlands (Feb 2023):
  <https://thelead.uk/gary-gave-free-cannabis-oil-sick-and-dying-liverpool-judge-gave-him-three-years>
- Liverpool Echo, the Lime Street stop of 24 October 2020, the February 2022 raid, the three-year
  sentence and Judge David Swinnerton's remark (26 Feb 2024):
  <https://www.liverpoolecho.co.uk/news/liverpool-news/cannabis-martyr-jailed-supplying-drugs-28703837>
- The Post (Liverpool), the February 2024 release and the founder's account (Mar 2024):
  <https://www.livpost.co.uk/gary-youds-kensingtons-cannabis-king/>
- Liverpool Echo, "This Week in Court" — the chronology to the 18 February 2026 raid (28 Mar 2026):
  <https://www.liverpoolecho.co.uk/news/liverpool-news/citys-cannabis-martyr-whose-one-33654240>
- Liverpool Echo, family reaction after Gary Youds's April 2026 sentencing (3 May 2026):
  <https://www.liverpoolecho.co.uk/news/liverpool-news/mum-man-repeatedly-sent-prison-33857039>
- Reason (Mattha Busby), "After 2 decades of raids and prison stints" — the founding, £60,000, the
  4:20 p.m. opening, 400 members, the arrest and conviction tally, the 20 April 2024 reopening, the
  2026 release and reopening (8 Aug 2026):
  <https://reason.com/2026/08/08/after-2-decades-of-raids-and-prison-stints-liverpools-cannabis-martyr-is-still-fighting-for-freedom/>
- *leafie*, report on Youds, Chillin Rooms and the CTA harm-reduction research approach; the work is
  the Cannabis Trade Association's own, prepared for an independent government adviser (13 July 2026):
  <https://www.leafie.co.uk/cannabis/andy-burnham-legalise-cannabis-claims/>
- The Simpa Life / Green Queen Magazine, interview with Gary Youds on Chillin Rooms, local economic
  aspirations, growing and app integration (19 Aug 2026; advocacy/interview source, not impact
  evidence): <https://thesimpalife.com/other-outlets/the-chillin-rooms-in-conversation-with-gary-youds>
- Ministry of Justice, Prison performance data 2024 to 2025 (prison place/prisoner unit costs):
  <https://www.gov.uk/government/publications/prison-performance-data-2024-to-2025>
- Baltes-Flueckiger et al., Weed Care randomised regulated-access study protocol and two-year
  observational phase (Frontiers in Psychiatry, 2023):
  <https://www.frontiersin.org/journals/psychiatry/articles/10.3389/fpsyt.2023.1139325/full>
- AEA RCT Registry, The Social and Economic Consequences of Cannabis Legalization: A Randomized
  Controlled Trial (Swiss statutory pilot design, labour/criminal/education/consumption outcomes):
  <https://socialscienceregistry.org/trials/14517>
- Brown, Cohen and Felix, Economic Benefits and Social Costs of Legalizing Recreational Marijuana
  (Federal Reserve Bank of Kansas City, updated June 2024; combined economic/social outcome and
  difference-in-differences reference): <https://www.kansascityfed.org/documents/9825/rwp23-10browncohenfelix.pdf>

**Germany**
- Konsumcannabisgesetz (KCanG), official consolidated text and section pages:
  <https://www.gesetze-im-internet.de/kcang/> (§§ 1, 2, 3, 5, 6, 9, 10, 11, 12, 13, 14, 15, 16, 17,
  18, 19, 20, 21, 22, 23, 24, 25 and 26; e.g.
  <https://www.gesetze-im-internet.de/kcang/__19.html>)
- Gesetzentwurf der Bundesregierung, BT-Drs. 20/8704 (Begründung, section V treaty compatibility):
  <https://dserver.bundestag.de/btd/20/087/2008704.pdf>; quoted passage copy:
  <https://kripoz.de/wp-content/uploads/2024/12/bt-drs-20-14043.pdf>
- Bundestag Wissenschaftliche Dienste, EU-6-3000-024/23 (EU-law leeway; Framework Decision
  2004/757/JHA Art. 2; treaty-conform interpretation):
  <https://www.bundestag.de/resource/blob/959066/2bbc73133791ba5b6ea5bd26a1af6e44/EU-6-024-23-pdf-data.pdf>
- Critical opinion (Wegener, for the Bavarian State Chancellery):
  <https://stmgp.bayern.de/wp-content/uploads/2024/12/gutachten_cannabis-legalisierung.pdf>
- BMG Cannabis Act page (official ministry portal):
  <https://www.bundesgesundheitsministerium.de/service/gesetze-und-verordnungen/detail/cannabisgesetz.html>

**Spain**
- Marks (2019), *Defining "Personal Consumption" in Drug Legislation and Spanish Cannabis Clubs*,
  ICLQ:
  <https://www.cambridge.org/core/journals/international-and-comparative-law-quarterly/article/defining-personal-consumption-in-drug-legislation-and-spanish-cannabis-clubs/0D2BEE9038668D9215F6CD21AEF2C184>
- EMCDDA/EUDA, *Cannabis legislation in Europe* (2017):
  <https://www.euda.europa.eu/system/files/publications/4135/TD0217210ENN.pdf>
- Pannagh case history (STS 788/2015; STC 37/2018; STS 352/2018; Ebers STS 484/2015 / STC
  146/2017; Three Monkeys STS 596/2015):
  <https://pannagh.org/pannagh-history-and-legacy-cannabis-social-club>
- Boletín Oficial del Estado — primary texts: STC 144/2017 of 14 Dec 2017
  (Navarra, Ley Foral 24/2014, unconstitutional and void), <https://www.boe.es/buscar/doc.php?id=BOE-A-2018-606>;
  STC 100/2018 of 19 Sep 2018 (Catalonia, Ley 13/2017, unconstitutional and void; records STC 29/2018 as the Basque law),
  <https://www.boe.es/diario_boe/txt.php?id=BOE-A-2018-13998>
- iJESPoL jurisprudence survey (secondary; the BOE texts above correct its attribution of the Navarra annulment to STC 29/2018):
  <https://www.ijespol.es/wp-content/uploads/2024/05/27.-ASOCIACIONES-DE-CONSUMIDORES-DE-CANNABIS.-REGULACION-LEGAL-Y-JURISPRUDENCIA.pdf>
- Iustel on STC 100/2018 (Catalonia Ley 13/2017 void):
  <https://www.iustel.com/diario_del_derecho/noticia.asp?ref_iustel=1181095>
- Zaragoza repository survey (STC 144/2017 vs 100/2018 discrepancy):
  <https://zaguan.unizar.es/record/155543/files/TAZ-TFG-2022-3161.pdf>
- Plan Nacional sobre Drogas, FEAD Memoria 2022 (prosecution-service reading of the CSC cycle):
  <https://pnsd.sanidad.gob.es/noticiasEventos/actualidad/2023_Actualidadnoticias/pdf/20230927_FEAD_Memoria2022_Digital.pdf>
- TNI on the Constitutional Court decisions:
  <https://www.tni.org/en/article/the-new-decisions-of-the-constitutional-court-the-end-of-cannabis-tolerance-in-spain?translation=es>
- Alvarez-Roldán (2026), *The rise and decline of cannabis social clubs in Spain*:
  <https://www.sciencedirect.com/science/article/pii/S0955395926000575>

**Data protection**
- GDPR (Regulation (EU) 2016/679), Arts. 5, 9, 17, 32:
  <https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32016R0679>
