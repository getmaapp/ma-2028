---
header: MA 2028
---

# Ma 2028 — a white paper on licensed home growing and cannabis social clubs in the United Kingdom

**Author:** 庄稼 @jia, founder, Ma App
**Companion documents:** [The Testament of a Farmer](https://github.com/getmaapp/ma-2028/blob/main/TESTAMENT.md) is the moral case. [Cannabis Control Conventions, UK Law, and CSC Models](https://github.com/getmaapp/ma-2028/blob/main/LEGAL_RESEARCH.md) is the legal research base. [Ma 2028 — the two-page summary](https://github.com/getmaapp/ma-2028/blob/main/SUMMARY.md) is the public introduction. This paper condenses the case for decision-makers. It is design research, not legal advice.

<script type="text/javascript" src="https://cdn.jsdelivr.net/npm/mermaid@10/dist/mermaid.min.js"></script>
<script type="text/javascript">
  document.addEventListener("DOMContentLoaded", function() {
    mermaid.initialize({ startOnLoad: true, theme: 'neutral' });
  });
</script>

## Foreword

A manifesto makes a promise; a white paper makes a plan. In 1928 the United Kingdom first prohibited cannabis as a drug, attaching it as an addendum to the Dangerous Drugs Act 1920. In 2028 that century completes. This paper is what we intend to put in front of the people who will decide — ministers and Home Office officials, the ACMD, parliamentarians, councillors, researchers, journalists — and it is written to be checked line by line. Two dates organise it. **20 April 2027**: we open the source of the Ma client to the public, under AGPL-3.0. **2028**: the centenary, which we intend to meet with the balance prohibition never allowed.

## Executive summary

**1. The problem.** The 2018 medical reform (SI 2018/1055, in force 1 November 2018) allowed doctors on the GMC Specialist Register to prescribe cannabis-based medicines. It did not create a traditional-herbal route, legalise home growing for patients, create a general social-club licence or provide a lawful route for many existing cannabis livelihoods. Section 1.3 sets out the human cost through one publicly reported Liverpool case.

**2. The evidence base.** The appendix examines the UN treaties, UK law, Home Office licensing, Spanish and German club models and a drafted Liverpool study. Its central finding is narrow: **a finite, protocol-bound research pilot is legally plausible under existing UK powers**. MDA 1971 s. 7 and MDR 2001 regs. 5, 12 and 13 provide the route. No licence or approval has been granted, and ordinary club supply would remain unlawful.

**3. The proposal — three steps, in order.** *Now:* Ma operates the verified patient and professional community the law allows. *The bridge:* a Home Office research licence in three arms, lightest first — a venue where participants use their own prescribed medicine; distribution of licensed medicine; licensed cultivation last. An independent study would measure safety, community effects, costs and benefits, and publish null and adverse results. *The destination:* a UK statute for licensed clubs and patient-growers, a pharmacy-only herbal-registration route for defined preparations, and lawful self-employment inside registered frameworks. The worked model tests six plants, two cycles a year and a £10-per-gram ceiling; §3.5 shows the assumptions, turnover and costs.

**4. The controls.** Ma's control catalogue (C1–C18 in the appendix) maps legal duties to shipped or switched-off features: identity checks, member limits, plant-count records, distribution and destruction logs, and regulator-ready exports. Operational records are auditable. Private messages are end-to-end encrypted: the server holds ciphertext, not keys.

**5. Fixed rules.** No unlicensed in-app cannabis sale, payment, shipping or delivery. No public promotion. No distribution feature where the law and licences do not affirmatively allow it. These rules govern the community and club surface. They do not prevent licensed pharmacies from dispensing cannabis-based medicines against valid specialist prescriptions through the planned, separately reviewed medical service.

**6. The ask.** The Home Office should take the meeting and examine the research route. The ACMD should advise on the research questions. The MHRA should assess the herbal-registration route and identify any scheduling or treaty barrier. Parliament should prepare the centenary statute. The community should verify, organise and read the client code when it opens on 20 April 2027.

## §1 The problem — a century against the plant's culture

### 1.1 1928–2028

Cannabis arrived in British law as an addendum: on 28 September 1928 — the day the Geneva Opium Convention took effect — the Dangerous Drugs Act 1925 was brought into force, extending the Dangerous Drugs Act 1920 to "Indian hemp". The plant was already old in Britain: a tincture bottle stood in the Victorian chemist's cabinet among the patent medicines. The 1928 change did not distinguish medicinal from other use. Five thousand years of recorded use in ancient China, India and nineteenth-century Western medicine gave no exemption.

The 2020 CND vote (27–25 with one abstention) deleted cannabis from Schedule IV of the Single Convention in recognition of its therapeutic value, while leaving it in Schedule I under that schedule's full controls. International law recognised a medical use. It did not settle the case for home growing or social clubs.

### 1.2 The half-door of 2018

On 1 November 2018, SI 2018/1055 moved cannabis-based products for medicinal use in humans to Schedule 2 of the Misuse of Drugs Regulations 2001 — for the first time, a doctor could prescribe. But only a doctor on the GMC Specialist Register; only on a named-patient basis; and, in England, Wales and Scotland (Northern Ireland's instrument is separate). What the change permitted was a prescription route. What it did not do, and the Home Office's own guidance confirms: it did not legalise any non-prescribed possession, any home growing, or any form of collective or club supply. Four doors stayed shut:

1. **No exemption for traditional medicine.** Part 7 of the Human Medicines Regulations 2012 creates the **traditional herbal registration**: for a herbal medicine with thirty years' continuous medicinal use, fifteen of them in Britain or an approved country, administered externally, orally or by inhalation, not harmful under normal use, with effects plausible on the basis of long-standing experience. The scheme says that this use need not have rested on an authorisation. Cannabis readily meets the history-of-use requirement. That does not prove safety or satisfy the other conditions: those are findings for the MHRA. Scheduling blocks the route before that assessment, because a prescription-only controlled drug cannot be "appropriate for use without a medical practitioner". §3.4 proposes a pharmacy-only form of registration and identifies the remaining legal questions.
2. **No home growing for patients.** Section 6 of the MDA 1971 makes it an offence to cultivate *any* plant of the genus *Cannabis* — any plant, whatever its strength. Section 6 does not read prescriptions.
3. **No social club.** No lawful general route exists in the United Kingdom.
4. **No lawful route for many existing livelihoods.** The people who built this culture — growers, carers, educators and stewards — were left outside the lawful economy in the work they know best.

### 1.3 The cost, on the public record

Policy should be argued from populations, but populations are made of cases, and one Liverpool case is a matter of public record. The Chillin Rooms was conceived at a Liverpool cannabis conference in 2002 — *Cannabis: Shaping a New Agenda* — by a founder inspired by the cafés of Amsterdam, and opened in March 2005 in a derelict former taxi office, at 4:20 in the afternoon, after the council refused a licence, with sixty thousand pounds of its founder's own money behind it, a five-pound door, no alcohol and live music. Twenty-one years of public record follow: more than thirty arrests, ten convictions and four prison sentences — the last of eighteen weeks, in April 2026 — and, after each, a room that reopened; a community interest company incorporated in 2024 and dissolved in April 2026; a successor community interest company, company 17580017, incorporated on 13 November 2026. **This paper records only the reported facts relevant to repeated enforcement and its costs; it is not a complete case history. It states no unverified charge or court date, comments on no pending case, and Ma does not seek to influence any proceedings.** The case is cited for one reason: it shows, in dates and dockets, what a half-built settlement costs the people who live under it — and the appendix's study design exists to price that cost rather than assert it: the public, household and community costs of imprisonment versus lawful licensed participation, measured with published unit costs, never assumed.

### 1.4 Why prohibition fails policy's own test

Policy's oldest duty is to reduce harm. Prohibition did not end harm; it moved harm — into cells, into records, into lost livelihoods, into families afraid to speak. It turned skilled growers into suspects instead of taxpayers and neighbours. It left patients choosing between an expensive private prescription and the illicit market. And it built nothing: no registry, no ledger, no cap, no test, no audit — none of the machinery a controlled substance is supposed to have. The question for 2028 is not whether the plant will be part of British life; a century proves that it will. The question is whether it continues underground, unregulated and untaxed, or comes home — to medicine, to community, and to law.

### 1.5 Where the sector and the rules have parted company

The paper so far describes the law. The sector describes something else. Private clinics prescribe cannabis-based medicines at scale and advertise their services on social media, including through sponsored creators. Boots, the country's largest chemist, opened an online medical cannabis service, SureLeaf, in November 2026. A clinic may advertise its service, and a pharmacy may run a clinic. Neither activity is unlawful in itself.

The medicines rules still constrain what may be promoted. A person may not publish an advertisement for a medicinal product that has no marketing authorisation or herbal registration (HMR 2012 reg. 279). Unlicensed specials, the form most cannabis prescriptions take, may not be advertised by anyone at all (reg. 167(3)). No advertisement may be published that is likely to lead to the use of a prescription-only medicine (reg. 284), and a sponsored creator's post is the sponsor's publication (reg. 277). Clinics generally frame their advertisements as promotion of a service rather than a named medicine. That distinction does not settle whether every advertisement complies; each depends on its content and presentation.

The result is an inversion the law should address. **A quality-controlled, pharmacy-supplied herbal preparation cannot enter the traditional-herbal register, while clinic services built around unlicensed prescriptions are being promoted through influencer sponsorship.** Registering a defined product, licensing the room and enforcing the advertising rules would bring public information and lawful practice back together. The present settlement also favours corporate clinic brands with advertising budgets while grassroots rooms remain outside the law. Reform should not transfer the whole legal market to the few organisations that can afford the highest entry costs.

## §2 The legal landscape

### 2.1 The United Kingdom today

Cannabis and cannabis resin are Class B under the Misuse of Drugs Act 1971. Sections 4–6 criminalise production, supply (including gratuitous supply), possession, possession with intent to supply, and cultivation of any cannabis plant; the Home Office's own guidance confirms cultivation is an offence regardless of THC content unless licensed. The Misuse of Drugs Regulations 2001 hold cannabis in Schedule 1 — lawful only under Home Office licence. The Home Office acts as the UK's National Cannabis Agency, the domestic implementation of Articles 23 and 28 of the Single Convention: domestic licences are premises-, schedule- and activity-specific, conditional on DBS-checked named persons, secure storage, record-keeping, loss reporting and witnessed destruction. Industrial hemp is licensed only for approved low-THC (≤0.2%) varieties grown outdoors for fibre and seed; flowers and leaves remain controlled. There is **no general cannabis social club route in the UK today** — an inference from the offence texts and published licensing scope, not from any titled rule — and it is precisely because the prohibition is unambiguous that the lawful route this paper proposes must come through the licensing powers that already exist.

*Figure 1 — what is lawful in the United Kingdom today. The research route is a branch of the existing law, not a departure from it.*

```mermaid
flowchart TD
    A["Cultivate, supply or possess cannabis in the UK"] --> B{"A valid specialist prescription<br/>for a cannabis-based medicine?"}
    B -- Yes --> C["Possession and use are lawful<br/>within the prescription"]
    B -- No --> D{"A Home Office licence<br/>or other lawful authority?"}
    D -- Yes --> E["Lawful only within its terms"]
    D -- No --> F["Offence: MDA 1971 ss.4–6"]
    E -- "For research" --> G["MDA s.7; MDR regs. 5, 12, 13<br/>plus ethics and other approvals where required"]
    C --> H["A prescription does not permit<br/>home growing or club supply"]
    F --> I["No general route today for patient home growing,<br/>club supply or a traditional-medicine exemption"]
```

### 2.2 The treaty frame — honestly contested

The 1961 Single Convention obliges parties to limit cannabis to medical and scientific purposes (Art. 4(c)), to subject any permitted cultivation to national-agency control (Art. 28(1), importing the Art. 23 machinery: designated plots, licensed cultivators, total crop delivery to the agency, state monopoly on wholesale), to file annual estimates and statistical returns with the INCB (Arts. 19–20), and to licence trade and distribution (Arts. 29–30). The 1971 Convention controls THC itself in Schedule I. The penal clause (Art. 36) is hedged by carve-outs — "subject to its constitutional limitations", domestic-law conformity, and a treatment-instead-of-punishment option.

The fault line is real and unresolved. The INCB reads the conventions as barring any legalised non-medical supply; Uruguay (2013), Canada (2018), Malta (2021) and Germany (2024) have legislated anyway, and no treaty sanction beyond dialogue has followed. **This position is contested, and this paper says so where it matters.** What matters for Ma 2028 is that the bridge route does not need to win that argument: medical and scientific purposes are the treaty's express permission (Art. 4(c)), the INCB itself accepts that medical programmes run under Art. 28/23 agency controls are compliant, and a protocol-bound research pilot sits inside that safe harbour by construction. The destination statute would engage the contested debate — Germany's government argues its club law stays within the conventions because club supply is non-commercial collective self-cultivation within a prohibition framework, and the INCB rejects that reading. Both publish their reasons; a decision-maker can read both.

### 2.3 Germany 2024 — the codified precedent

Germany's Konsumcannabisgesetz (in force 1 April 2024; club provisions 1 July 2024) is the first fully codified club licence regime: registered non-profit associations, ≤500 members, 18+ and resident, one club per member; distribution caps of 25 g/day and 50 g/month (30 g/month and ≤10% THC for 18–21-year-olds); private home cultivation of up to three plants and 50 g at home; hand-to-hand distribution on fenced premises with ID checked at every handover; no on-site consumption; a total advertising and sponsorship ban; a 200-metre school-distance rule; cost-recovery accounting; five-year distribution records with anonymised annual returns to the authority; mandatory prevention officers and youth-protection concepts; documented destruction of non-distributable product. Contested at the UN, operating on the ground: evidence that a state can license clubs without losing control of the supply.

### 2.4 Spain — the cost of doctrine without statute

Spain's clubs ran for a decade on judicial doctrine — "shared consumption" — with no statute, no licence, no registry. The Supreme Court's 2015 judgments refused to extend the doctrine to clubs at scale, and the Constitutional Court annulled the regional statutes of Navarra and Catalonia for invading state competence over criminal law. The lesson is structural, and Ma adopts it as a design rule: tolerance without regulation is a lease with the courts as landlord — and a club's records, in a grey zone, are exhibits waiting for a courtroom.

## §3 The proposal — three steps toward 2028

*Figure 2 — the three steps, with the fail-closed branch drawn: if the licence is not granted, nothing switches on and the campaign continues.*

```mermaid
flowchart TD
    N["Now: the lawful community — verified patients, prescribers,<br/>clinics and pharmacies; no unlicensed selling, sourcing or promotion"] --> L["Apply for a Home Office research licence<br/>(MDA 1971 s.7; MDR 2001 regs. 5, 12, 13)"]
    L --> A1["Arm 1: consumption venue<br/>(MDR reg. 13)"]
    L --> A2["Arm 2: distribution of<br/>licensed medicine"]
    L --> A3["Arm 3: licensed<br/>cultivation"]
    A1 --> Q{"Licence and other<br/>approvals granted?"}
    A2 --> Q
    A3 --> Q
    Q -- Yes --> P["Pilot live: operational and audit data;<br/>independent study, nulls published"]
    Q -- No --> X["Features stay switched off;<br/>the campaign continues"]
    P --> B["2028: the centenary brief to Parliament"]
    X --> B
    B --> S["The destination: a UK club statute — licensed clubs,<br/>licensed patient-growers and a pharmacy-only herbal registration"]
```

### 3.1 Step one: what is lawful now

Ma operates today as a verified patient and professional community. Private messages are end-to-end encrypted on the post-quantum Signal protocol. Groups and discussions are public by default and moderated.

Prescribers are checked against the GMC Specialist Register, nurses against the NMC, clinics against the CQC and pharmacies against the GPhC register. Discussion channels provide report and block controls and a 24-hour moderation SLA. No unlicensed selling, sourcing or promotion is permitted.

Privacy is proved, not promised. The client's source will be public from 20 April 2027 (4/20/2027); until then, the promise rests on the published design: for private messages, the server holds ciphertext, not keys. This lawful community ships today.

**Self-employment inside the law, concretely.** CQC registers the _provider_ — the legal entity that carries on the regulated activity — not the clinicians it engages. An organisation must register, appoint a nominated individual as its accountable contact, and have a registered manager in day-to-day charge of each regulated activity at each location; that manager shares legal responsibility with the provider ([CQC, _What is registration_](https://www.cqc.org.uk/guidance-providers/registration/what-registration)). A clinician engaged by that organisation practises under its registration and its governance — its policies, DBS checks, indemnity, audits and complaints route. A clinician who carries on the regulated activity in their own name must register individually. So the self-employment Ma supports for clinicians is independent practice _under_ a registered provider, not freelance practice outside one.

Ma's founder has incorporated that provider: **Me and Ma Clinic Community Interest Company** (Companies House 16566478), a community interest company with the statutory asset lock and dividend cap, set up to provide treatment by telemedicine and to generate evidence for research. It describes itself as patient-owned. It will not see a patient until it is registered with CQC.

### 3.2 Step two: the bridge — a Home Office research licence

Britain does not need a new law to begin. The Misuse of Drugs Act 1971, s. 7, empowers regulations making otherwise unlawful production, supply, possession and cultivation lawful under licence; MDR 2001 regs. 5 and 12 implement that power, and reg. 13 already permits premises-approved cannabis research including smoking. A genuine, protocol-bound pilot is therefore **legally plausible under existing powers, without primary legislation**. We propose the pilot in three arms, lightest first, so that the first step asks for the least and teaches the most.

**Arm 1 — the consumption venue (MDR reg. 13).** The lightest door, and the one we would submit first. No supply at all: participants hold their own valid prescriptions and consume their own medicine on premises the Secretary of State approves for research — which is what reg. 13 already permits. The Chillin Rooms was a room, not a grow; this arm studies what a supervised, verified, alcohol-free venue does for safety, adherence, social connection and diversion. No Schedule 1 custody, no Article 23 crop, no participant fee.

**Arm 2 — distribution of licensed medicine (MDA s. 7; MDR regs. 5, 13).** Product sourced from a manufacturer already licensed to make cannabis-based medicines in Britain, distributed to enrolled participants through a licensed research site under protocol. No club cultivation; the research question is the club as a distribution and care node — quantity caps, ledgers, pharmacist-grade custody.

**Arm 3 — licensed cultivation (MDA s. 7; MDR reg. 12).** The heaviest door, and last: licensed cultivation with crop accounting, testing the grower-to-club model of §3.5 on licensed premises. Home cultivation by participants is a further and harder arm; it is not proposed for the first pilot.

Whichever arms proceed, the law requires the same five things:

- **Research must be the real purpose.** Preregistered questions, defined endpoints, eligibility criteria, finite duration, monitoring and stopping rules. Members become enrolled research participants; open-ended supply to paying members would not become lawful merely because the operator called it a pilot, and it is not proposed.
- **The whole chain needs authorisation** — cultivation, harvesting, processing, storage, transport, supply, participant possession and destruction, across the licensed entities, premises and personnel.
- **Agency control, not an agency warehouse.** Article 23 requires the agency to take the total crop into its possession. In British practice the Home Office discharges that duty through licensing and accounting: it licenses private cultivators and manufacturers under premises-specific conditions, records, secure storage and witnessed destruction — as it already does for licensed cannabis-based medicines. The pilot follows that practice — DFLU-licensed cultivation, crop accounting, release of stock to licensed research sites. The physical custody, title and release mechanics are for DFLU and counsel to settle.
- **The other approvals stack** — MHRA clinical-trial authorisation where applicable, HRA and Research Ethics Committee review, DBS checks, premises approval under reg. 13 for any on-site consumption arm.
- **Ma's role is record-keeping and audit infrastructure.** The licence attaches to the club and its premises, not to a software vendor; Ma enforces protocol quantities, logs distribution, and produces regulator-ready exports — unless separately licensed for another role, it does not direct supply or take ownership.

Honest limits, stated plainly: this route is plausible, not granted. A licence is a discretionary authorisation to be applied for, conditioned, and policed — not an entitlement, and not an exemption for ordinary club supply.

### 3.3 The study that goes with it — Liverpool, longitudinal

The drafted Chillin Rooms study (appendix §2.7) is the evidence engine for the whole programme. An independent research body owns the protocol and publication; hypotheses, endpoints and stopping rules are preregistered; cohorts are measured separately — patients, an embedded individual case with separate consent, site staff, growers at separately licensed locations, and residents, businesses and public systems. Follow-up runs baseline, three, six and twelve months, then six-monthly, over three to five years, against matched comparison groups. Two design rules distinguish it from advocacy dressed as research: **net, not gross** — local value added minus leakage, displacement, compliance and public costs, with fiscal transfers never double-counted as benefit; and **the imprisonment counterfactual measured, not assumed** — the observed justice-system costs of the present model priced against lawful licensed participation, with deterrent and rehabilitation effects measured too. Null and adverse findings publish. Due diligence is real: the former Chillin Rooms CIC was dissolved in April 2026, and a successor CIC, company 17580017, was incorporated on 13 November 2026. Its officers, finances, premises and capacity must be verified before any application. No current licence exists; community-benefit claims are hypotheses to test. One rule is fixed before any protocol: **no participant is charged for anything a study supplies.** Charging people to receive a research substance raises inducement, product-liability and manufacturing-standard questions under UK research governance; any cost-recovery fee model would need explicit Research Ethics Committee and Home Office clearance before a gram moved — and Arm 1 charges nothing by construction, because it supplies nothing.

### 3.4 Step three: the destination — a UK Cannabis Clubs Act for the centenary

The statute we would argue for in 2028, German-shaped and UK-adapted, as design targets rather than a bill:

- **Clubs:** licensed, registered non-profit associations or community interest companies; 18+; residence-verified; one club per member; officers DBS-checked; a named prevention officer; health- and youth-protection concepts; licence terms capped and revocable. A CIC limited by shares may distribute no more than 35% of distributable profits as dividends (Community Interest Company Regulations 2005, regs. 22–23). The proposed club would commit at least 65% to remain in the asset-locked company for community purposes, including local grants. That is a constitutional and licensing commitment, not an automatic grant-making rule created by CIC law; a CIC limited by guarantee distributes no dividends. Unlike Germany, **no member ceiling** is proposed. Germany's 500-member cap can fragment large communities and leave demand outside licensed clubs. A UK statute should control scale through licensed premises, cultivation limits and the per-member record, not headcount alone.
- **Scale without commercialisation.** There is no member ceiling; these guardrails take its place. Premises and cultivation-area limits tied to DFLU security tiers and local planning. Statutory caps on executive pay. Related-party transaction rules — no profit extracted through inflated management, supply or consultancy contracts, which is how a "non-profit" becomes a warehouse chain. One club per member and per-member gram caps enforced by the ledger, not by trust. A club may grow exactly as large as its ledgers can justify, and no larger.
- **Caps:** per-member distribution limits (25 g/day, 50 g/month as the German benchmark; 30 g/month and ≤10% THC for 18–21-year-olds), enforced by a per-member ledger, not trust.
- **Home growing — the licensed patient-grower.** Not a bare exemption but a licence with a supply side: a patient member may grow **six plants** at the residence, **up to two cycles a year**, registered, plant-count and harvest tracked through the ledger — and may **supply the club**, which distributes to members at a published cost-recovery price reviewed against actual costs. Germany lets members grow three plants for themselves alone; the UK model should let the patient-grower feed the club, because that is what turns a home-grow licence into a livelihood and the club into a community-owned supply. The smallest, most defensible door, and the one we would legislate first. §3.5 works the numbers.
- **Siting and conduct:** distance rules from schools and youth facilities (the German 200 m rule as benchmark, adapted to UK planning law); a total advertising and sponsorship ban; neutral packaging with THC/CBD disclosure; destruction duties for non-compliant product.
- **Records:** continuous per-member distribution logs, five-year retention, annual anonymised returns to the authority, on-demand electronic transmission, immediate loss reporting.
- **On-site consumption:** Germany bans it. Britain should decide deliberately — the research phase can study supervised consumption on reg. 13-approved premises, and the statute should follow the evidence, not the precedent.
- **Herbal medicine — a pharmacy-only registration.** Alongside the club statute, a medicines ask: admit defined cannabis preparations to the traditional herbal registration scheme as **pharmacy-only medicines** — reg. 131 allows exactly that classification. Standardised preparations with a stated strength, posology and route: oral extracts, vaporised flower by inhalation (reg. 125, condition C); grown to good agricultural practice, manufactured to GMP, described in an herbal monograph the licensing authority can establish under reg. 143A. What stands in the way is scheduling: a preparation admitted to the register would have to be rescheduled as that registered product. It has been done before — Epidyolex, a licensed cannabis-based medicine, was moved from Schedule 2 to Schedule 5 in 2020 (SI 2020/559) on the ACMD's advice. What the scheme asks in return is what it asks of every herbal medicine — not harmful under normal conditions of use (reg. 130(4)(b)), effects plausible on long experience (reg. 125(7)) — questions the MHRA is equipped to decide. This is the traditional-medicine exemption in regulated form: not an exemption from medicine, an entry into it.
- **Livelihoods designed in.** The German model keeps clubs non-commercial on purpose and lets no member supply the club; the lawful jobs there run around the licence — club officers and prevention officers, compliance and audit roles, cultivation staff at licensed sites, research staff, educators, stewards. Our model adds a rung Germany withheld: the **patient-grower who supplies the club**, paid per gram through the ledger, a livelihood from six plants. Verification infrastructure converts the culture's existing professionals instead of replacing them with corporate licence-holders, and self-employment runs inside registered frameworks — CQC-registered clinical services, GPhC-registered pharmacy premises, DFLU-licensed cultivation — never freelance outside them. This is how the model keeps the market from being captured: the caps, the cost-recovery price, the dividend cap and the asset lock, and the verification rails exist so that when the market arrives, it belongs to the patients, the growers, the clubs and the rooms that survived the raids — not to whoever writes the biggest cheque.

## §3.5 The worked model — six plants, a published price, a community interest company

The design target in numbers, so that anyone can re-run them when a variable changes.

**The structure.** A patient member holds a home-grow licence: six plants at the residence, up to two cycles a year. At the assumed yield of a kilogram a plant, that is twelve kilograms a year. The grower supplies the club, which distributes to members at the same published price for everyone. The worked model uses **£10 a gram as a ceiling**, reviewed against actual costs. The club pays the grower per gram (W); the difference pays staff, rent, testing, security and compliance. The five-pound entry fee helps pay for the room.

A CIC limited by shares may distribute no more than 35% of distributable profits as dividends. The model commits at least 65% to remain in the asset-locked company for community purposes, including local grants. A CIC limited by guarantee distributes no dividends. On winding up, the asset lock sends what remains to another asset-locked body (Community Interest Company Regulations 2005, regs. 22–23). The proposed pay caps and related-party controls keep the community purpose binding at thirty million pounds of turnover as well as at one and a half million.

**The formula.** Inputs: $M$ members · $q$ grams per member per month · $P$ price per gram · $p$ plants per grower · $y$ yield per plant (g) · $c$ cycles a year · $F$ entry fee · $v$ visits per member per month · $W$ paid to the grower per gram · $O$ annual operating cost · $L$ loaded cost per full-time post.

1. Annual demand (g): $D = 12Mq$
2. Monthly demand (g): $D_m = Mq$
3. Supply per grower a year (g): $S = pyc$
4. Growers needed: $G = \left\lceil \dfrac{D}{S} \right\rceil$ — with the constants above, $G = \dfrac{Mq}{1000}$, and growers as a share of members $= \dfrac{q}{10}\,\%$
5. Plants in cultivation at once: $Gp$; plant-cycles a year: $Gpc$
6. Distribution revenue: $R_d = DP$
7. Entry revenue: $R_e = 12MvF$
8. Total revenue: $R = R_d + R_e$
9. Grower income per grower a year: $I_g = WS$; total to growers: $WD$
10. Club gross margin: $(P - W)D + R_e$
11. Surplus after operating cost: $(P - W)D + R_e - O$ — the community allocation depends on distributable profit and the club's constitutional commitment, not turnover alone
12. Jobs supported (FTE): $\dfrac{(P - W)D + R_e - O_{\text{non-staff}}}{L}$
13. Cost-recovery price: $P^{*} = W + \dfrac{O - R_e}{D}$
14. Member spend a month: $Pq$

**Headline numbers at £10 a gram, a kilogram a plant, two cycles.** One grower supplies 12,000 g a year; one member needs 300–600 g. So a grower supplies forty members at 25 g or twenty at 50 g. Growers are 2.5–5% of the membership before rounding up partial growing places.

The table shows **distribution turnover before grower payments and every other cost**. It does not show profit.

| Members | 25 g/mo: g/month | kg/yr | Growers | Turnover/yr | 50 g/mo: g/month | kg/yr | Growers | Turnover/yr |
|---|---|---|---|---|---|---|---|---|
| 500 | 12,500 | 150 | 13 | £1.5m | 25,000 | 300 | 25 | £3.0m |
| 1,000 | 25,000 | 300 | 25 | £3.0m | 50,000 | 600 | 50 | £6.0m |
| 2,500 | 62,500 | 750 | 63 | £7.5m | 125,000 | 1,500 | 125 | £15.0m |
| 5,000 | 125,000 | 1,500 | 125 | £15.0m | 250,000 | 3,000 | 250 | £30.0m |

Plants in cultivation at once run from 78 (500 members at 25 g) to 1,500 (5,000 at 50 g), spread across homes rather than one warehouse. Member spend is £250–£500 a month. The model directs that spending to identified growers and a regulated community venue rather than an unknown supplier.

**Where the £10 goes.** £10 is the ceiling charged to members; the split is W, paid to the grower, and £10 − W, the club's gross for staff, rent, testing, security and compliance. At the illustrative W = £4, each grower earns £48,000 a year gross, and the club's distribution gross runs from £900,000 a year at 500 members and 25 g to £18m at 5,000 and 50 g. That is the finding to design around: at a kilogram a plant, £10 a gram over-generates, and a £30m-turnover club is hard to call cost recovery unless the accounts show where every pound goes.

Two rules answer that risk. First, **£10 is a ceiling, not a fixed point**. Line 13 sets the price from actual cost. Whether cost per gram falls as a club grows is an empirical question the pilot should measure; this paper does not assume that it does. Second, **the surplus rules** limit dividends, keep assets locked and commit retained surplus to community purposes. Executive pay and related-party transactions are capped, and every gram appears in the per-member record the regulator can inspect.

**The entry fee.** Five pounds a visit has always been the Chillin Rooms' door, and it stays. Entry revenue = M × v × 12 × £5: £30,000 to £240,000 a year at 500 members, £300,000 to £2.4m at 5,000, for one to eight visits a month. At 25 g a month it adds roughly 8% on top of distribution at weekly visits — a social-venue income that pays for the room; the grams pay for the grow.

**Sensitivity — the assumption that moves everything.** A kilogram a plant is a strong yield; at half, growers double; at a quarter, they quadruple. One outdoor cycle halves supply per grower. Re-run line 4.

| Yield per plant | Supply/grower/yr | Growers: 500 @ 25 g | Growers: 5,000 @ 50 g |
|---|---|---|---|
| 1,000 g (as specified) | 12 kg | 13 | 250 |
| 500 g | 6 kg | 25 | 500 |
| 250 g | 3 kg | 50 | 1,000 |
| 1,000 g, one outdoor cycle | 6 kg | 25 | 500 |

**What must be true for any of this to be lawful.** Every line is a design target, not today's law. The model needs a patient home-grow licence (six plants, two cycles — s. 6 today criminalises any plant), a club supply licence, and licensed grower-to-club supply (s. 4 covers supply to another with no commerciality requirement). Germany does not let members supply their club; this is a UK innovation, and it is what turns the home-grow licence into a livelihoods engine rather than a self-cultivation circle. Crop accounting runs through the ledgers of §4; the published price prevents private price negotiation between grower and member; and the dividend cap, asset lock and pay caps keep "not only for profit" true at scale.

## §4 The machinery — what Ma builds

Balance needs machinery, and machinery is patient. The appendix maps eighteen control capabilities (C1–C18) onto Ma's shipped stack: third-party identity verification, role and permission separation, fail-closed feature flags, structured audit records, end-to-end encryption and a 24-hour moderation SLA. Condensed:

| Capability | Legal anchor | Status |
|---|---|---|
| Tiered identity and age verification (18+; government ID) | German KCanG §§ 16, 19; existing Ma verification | shipped |
| Age-tiered quantity and THC limits | KCanG § 19(3) | build-dark |
| Per-member quantity ledger, hard daily/monthly caps | KCanG § 19(3); UN Arts. 19–20 accounting logic | build-dark |
| Home-grower plant-count journal and harvest declaration | KCanG §§ 3, 9; Art. 28 cultivation control | build-dark |
| Distribution logging: member, grams, THC %, date | KCanG §§ 19, 26 | build-dark |
| Membership registry: one club per member; capacity gates configurable per jurisdiction | KCanG § 16 | build-dark |
| Cost-recovery accounting transparency | KCanG §§ 24–25 | build-dark |
| Audit trail and regulator-ready anonymised exports | KCanG § 26; UK licensee record duties | build-dark |
| Destruction workflow with dual attestation | KCanG § 18; MDR regs. 26–27 analogue | build-dark |
| Jurisdiction gating, fail-closed, default OFF | treaty variability; UK prohibition | shipped pattern |
| Research participation, consent and cohort separation | UK research ethics; GDPR Arts. 9–10 | study-gated |

"Build-dark" means built now, enabled nowhere: activation requires a jurisdiction pack — caps, retention, distances, reporting format — plus legal sign-off and a data-protection impact assessment. The build cost is the same whatever any legislature decides; the machinery waits, fail-closed, for the law.

### 4.1 Privacy architecture

Two kinds of record, treated oppositely. **Operational records** — registries, ledgers, destruction and audit logs — are pseudonymised, retention-scoped, and exportable to the regulator in signed, machine-readable form; identity verification persists attestations and expiry, never document images; club membership and patient status are handled as special-category data under Article 9 GDPR, with explicit consent, purpose limitation and in-region storage. **Private messages** are end-to-end encrypted on the post-quantum Signal protocol; the server holds ciphertext, not keys; their content never enters ledgers, research datasets or exports. Groups and discussions are public by default and moderated. When account deletion comes, statutory ledgers are retained but pseudonymised; everything else goes. The regulator sees what the law says it must see, and nothing the law does not.

**Whose keys.** Pseudonymisation is only as strong as the distance between the ledger and the name. If Ma held both, a single warrant against Ma would re-identify every member of every club — a central honeypot, the opposite of the promise that the server holds no plaintext of private messages. So the design separates them: the name-to-identifier mapping and the export keys are held by the licensed club — the entity the law actually makes the record-keeper — and Ma holds ciphertext it cannot read. Regulator exports are produced under the club's keys; Ma is the conduit, never the custodian. Two limits are stated plainly. Keys can be compelled from the club, as they can from any licensee — which, in a licensed regime, is the point: the club's records must be auditable, and the protection Ma offers is against seizure of *Ma*, not against a lawful warrant on the licensee. And keys can be lost: zero-knowledge combined with the proposed five-year retention duty means a club that loses its keys loses its record, so every club needs a recovery path that does not reintroduce a Ma-side copy.

### 4.2 Hard invariants, every phase

No in-app sale, payment, shipping or delivery of cannabis. No public promotional content in any channel — and no sponsored placement, paid, gifted or bartered, for any clinic, pharmacy or prescriber, because Ma publishes whatever it disseminates (HMR 2012 reg. 277) and a promotional post carried on Ma would be Ma's publication. No club or grow feature visible in any jurisdiction whose flag is OFF — and flags default OFF everywhere. Grey-zone jurisdictions get no distribution features. These are not policies that flex with growth; they are the reason the platform can be trusted with the record-keeping role the research route requires.

**Scope of the invariant.** It governs cannabis as a controlled drug — the community and club surface. It does not govern the prescription-medicine rails. Cannabis-based products for medicinal use are Schedule 2 medicines: lawful to prescribe (GMC Specialist Register), dispense (GPhC-registered pharmacies) and sell against a valid prescription, a chain that moves lawfully in Britain today. The pharmacy counter in the Testament — prescribers' orders and payment inside the app — is designed on exactly that chain, held in the business design as a later review model with its own compliance assessment. Apple's guideline 1.4.3, which bans general cannabis commerce, expressly permits commerce by licensed legal entities — and a licensed pharmacy is one. The invariant bans the marketplace; it does not ban the dispensary.

**Medicines law on that surface — three rules, primary-sourced.** *Advertising.* The Human Medicines Regulations 2012 forbid publishing an advertisement likely to lead to the use of a prescription-only medicine (reg. 284), and go further for this plant: reg. 285 forbids publishing an advertisement for a medicinal product containing a substance in Schedules I to IV of the Narcotic Drugs Convention unless it is a Schedule III preparation — and cannabis is Schedule I. Most prescribed flower is a Schedule 2 special, not a Schedule III preparation, and reg. 285 carries no "general public" limit. Whether a prescriber-only availability list counts as an advertisement is a question for counsel and the MHRA; until it is answered, the counter is an ordering channel between a prescriber and a pharmacy the patient has chosen — never a public menu. A third rule binds most of today's prescriptions outright: unlicensed "special" medicines — the form most cannabis prescriptions take — may not be advertised by *any* person at all (reg. 167(3), condition B). *Inducements.* Reg. 300 forbids supplying, offering or promising any gift or pecuniary advantage in the promotion of medicines to persons qualified to prescribe or supply them, and forbids those persons from soliciting or accepting one. So no referral fee between prescriber, pharmacy and platform, ever; the platform's fee is published and identical for every pharmacy. *Free choice.* The patient chooses the pharmacy; the app presents options neutrally and steers none. Compliance with the GPhC's standards for registered premises is a condition of listing, not an extra.

## §5 Roadmap to 2028

Planning assumption, labelled as such: a Schedule 1 research licence and Research Ethics Committee review are commonly reckoned to take nine to eighteen months, and they can run in parallel. The roadmap is built around that assumption rather than against it.

- **Now.** Ma is live on the web and in iOS beta. The lawful community continues: the verified patient and prescriber community, everything the law allows today. Independent academic sponsorship is sought for the Arm 1 protocol; successor-entity due diligence proceeds; the control catalogue is built dark.
- **Early 2027.** The Arm 1 protocol — the consumption venue under reg. 13, the lightest door — is preregistered and submitted: premises approval, HRA and Research Ethics Committee review. Arms 2 and 3 are drafted behind it.
- **20 April 2027 (4/20/2027).** We open-source the Ma client at github.com/getmaapp/ma-client under AGPL-3.0 — auditable, forkable, checkable — putting verified, inspectable infrastructure in the community's hands on a date the community already keeps.
- **Late 2027 to 2028.** Determination on the submissions; if licensed, the pilot goes live behind protocol-specific jurisdiction packs — never before — and produces operational and audit data from its first day.
- **2028.** The centenary. Two deliverables, both honest to the timeline: a parliamentary brief delivered in the centenary year, and — if licensed — a pilot live and generating early operational data. The three-to-five-year longitudinal dataset is *not* promised for 2028; it feeds the post-2028 statutory review, which is exactly what a centenary statute should provide for.

### 5.1 Public progress checklist — how to verify our work

A white paper should be auditable by anyone who reads it. Readers, journalists, clinicians and parliamentarians can track our progress against seven checkpoints. The targets are ours, set by us; when we miss one, we will say so here rather than move it quietly.

- [ ] **1. Live lawful community and credential verification — active now.** *How to check:* visit getma.app (麻.app) on web or iOS beta. No unlicensed selling, sourcing or promotion is permitted in any channel; reports are actioned within the published 24-hour moderation SLA. Clinical and pharmacy badges are issued only against the GMC, NMC and CQC registers and the GPhC pharmacy register.
- [ ] **2. A clinic company, incorporated — active now; CQC registration a separate step.** *How to check:* the public Companies House record of Me and Ma Clinic Community Interest Company (16566478) — its status, its officers and its community-interest company status. CQC registration is the step on which the company will not see a patient. *Governance:* Ma's founder incorporated the company. Ma will verify it against the same public registers as any other clinic, will give it no preferential placement, and states the relationship here so readers can weigh it.
- [ ] **3. Independent sponsorship and a preregistered protocol — target: first half of 2027.** *How to check:* publication of the Arm 1 protocol under an independent university or research sponsor, with primary endpoints, comparison groups and the null-result commitment logged on a public registry (ISRCTN or OSF).
- [ ] **4. Successor operator entity — incorporated on 13 November 2026; due diligence next.** *How to check:* the public Companies House record of THE CHILLIN ROOMS LIVERPOOL HARM REDUCTION CENTRE CIC (17580017) — its active status, directors and governance, read from the filings. It succeeds company 15510504, dissolved in April 2026. Registration does not authorise controlled-drug activity or prove the operator's capacity.
- [ ] **5. Open-source client under AGPL-3.0 — target: 20 April 2027.** *How to check:* the public repository live at github.com/getmaapp/ma-client, so independent researchers can verify end-to-end encryption, fail-closed jurisdiction flags and the absence of plaintext storage for private messages.
- [ ] **6. Formal licence and ethics submissions — target: during 2027.** *How to check:* documented submission of the research-licence application (MDA 1971 s. 7; MDR 2001 regs. 5, 12, 13) to the Home Office's Drugs and Firearms Licensing Unit alongside HRA and Research Ethics Committee review — with no distribution or cultivation feature activated in the UK unless and until written licences are granted.
- [ ] **7. Centenary brief and baseline readiness — target: 2028.** *How to check:* delivery of the legislative briefing in the centenary year, with published operational and audit data from the pilot if licensed, and the open-source compliance tooling ready for statutory scrutiny. The centenary is dated by year here; the exact anniversary will be pinned to the Act before any dated event is announced.

## §6 What we ask

**Of the Home Office:** take the meeting. The statutory powers already exist — MDA s. 7, MDR regs. 5, 12 and 13. The study is drafted. The machinery is built and fail-closed. Nothing in the research route requires new law; it requires an authorisation, conditions and supervision — which is what the Home Office does all year, every year, as the National Cannabis Agency.

**Of the ACMD:** advise on the research questions and the protocol. The study's preregistered design — cohorts, counterfactuals, net-not-gross economics — was written to be improved by exactly this scrutiny.

**Of the MHRA:** say whether the traditional herbal registration scheme can admit a defined cannabis preparation as a pharmacy-only medicine — and if the obstacle is scheduling rather than the scheme, say that too, in writing, to the Home Office. Thirty years of use is the scheme's test; this plant has five thousand.

**Of parliamentarians and councillors:** design the centenary statute deliberately. Legislate the patient-grower licence first; it is the smallest, most defensible door. Write the club statute with the German precedent and Spain's caution both in view. And write livelihoods in from the first draft, so reform converts the culture's existing professionals instead of transferring their work to whoever can afford a corporate licence.

**Of researchers:** own the protocol, publish the nulls, and hold the independence the design assumes.

**Of the community:** join, verify and organise. The campaign room is #legaliseit. Read the code when it opens on 4/20/2027. And carry the argument — to councillors, to MPs, to anyone who will read this paper and check it.

## §7 Honest limits

A paper that asks to be checked must state its weaknesses plainly.

- **The research licence is plausible, not granted.** No Home Office licence, approval or sponsorship exists today. The route rests on verified statutory powers and treaty controls analysed in the appendix; activation requires the actual licence conditions, the other approvals, and specialist advice.
- **The destination engages contested treaty ground.** The bridge sits inside the uncontested medical-and-scientific safe harbour; a UK club statute would enter the same argument Germany entered and the INCB rejected. Both sides publish their reasons; the pilot's purpose is to give the argument evidence.
- **The Chillin Rooms study is a proposal.** Its operator entity must pass due diligence; its benefit claims are hypotheses to test; its independence must be real enough to publish null results.
- **The herbal registration is a question, not a promise.** Cannabis readily meets the scheme's history-of-use requirement, but the remaining conditions are not established by history alone. Whether a THC-bearing preparation can be pharmacy-supplied consistently with the 1971 Convention's Schedule I limits on THC is a treaty question the regulators must answer — a low-THC preparation may not face it. "Not harmful under normal conditions of use" is a finding the MHRA must make on evidence, not one this paper asserts.
- **The Chillin Rooms case is not a complete legal history.** §1.3 relies only on the cited public reporting. This paper states no unverified charge or court date, comments on no pending case, and Ma does not seek to influence any proceedings.
- **One medicines-law question is open.** Whether a prescriber-only availability list is an "advertisement" under HMR 2012 reg. 285 is for counsel and the MHRA; until it is answered, no menu exists (§4.2).
- **This paper is design research, not legal advice**, and it inherits the appendix's flagged uncertainties: contested treaty readings, single-sourced points, and analyses inferred from primary texts rather than issued rules. Everything is cited there, primary sources first.

## Conclusion

The Testament of a Farmer makes the promise: we are here to reduce harm — not to move it. This paper sets out the plan in statutes, licences and records. The first step exists today. The second needs independent sponsorship, ethics approval and a Home Office licence under powers that already exist. The third is a design for the centenary, written so that reform leaves room for the grassroots.

In 1928, an addendum declared the neighbour an invader. In 2028, the same country can bring the plant home — to medicine, to community and to law. **The controls are built. The study is drafted. The proposal is ready for scrutiny.** The Home Office can examine the research route now. Parliament can prepare the law for 2028.

Let's open the door. 🌱

*庄稼 @jia*
*Patient since 2022. Founder of Ma App.*
*getma.app — [麻.app](https://xn--mc7a.app)*

## Sources

- [*The Testament of a Farmer*](https://github.com/getmaapp/ma-2028/blob/main/TESTAMENT.md) — the moral case and the movement record.
- [*Appendix — Cannabis Control Conventions, UK Law, and CSC Models*](https://github.com/getmaapp/ma-2028/blob/main/LEGAL_RESEARCH.md) — the full legal apparatus: UN texts, UK legislation and guidance, Spanish and German club law, the study design, and all flags and caveats.
- Dangerous Drugs Act 1925 (15 & 16 Geo. 5 c. 74, Royal Assent 7 August 1925) — amends the Dangerous Drugs Act 1920 to apply to "Indian hemp"; brought into force by Order in Council on 28 September 1928, the day the 1925 Geneva Opium Convention took effect. legislation.gov.uk; Ferner and Aronson, *Medicines legislation and regulation in the United Kingdom 1500–2020*, Br J Clin Pharmacol 2023.
- The Misuse of Drugs (Amendment) (England, Wales and Scotland) Regulations 2020 (SI 2020/559) — Epidyolex from Schedule 2 to Schedule 5; Home Office Circular 001/2020.
- Boots Online Doctor, SureLeaf launch announcement, 16 November 2026; *The Pharmaceutical Journal*, 16 November 2026.
- Misuse of Drugs Act 1971, ss. 4–7; Misuse of Drugs Regulations 2001, regs. 5, 12, 13, 16A; SI 2018/1055 — legislation.gov.uk.
- Human Medicines Regulations 2012, Part 7 (traditional herbal registrations: regs. 125, 125A, 130, 130A, 131, 143A); reg. 167 (special medicinal products, including the no-advertisement condition); regs. 277 and 279 (publication includes procuring publication by another; no advertisement for a product without an authorisation or registration); regs. 284, 285 and 300 (prescription-only advertising, narcotic-substance advertising, inducements) — legislation.gov.uk.
- Konsumcannabisgesetz (KCanG), gesetze-im-internet.de — the German club regime.
- Community Interest Company Regulations 2005, regs. 22–23 — the dividend cap (35% of distributable profits) and the asset lock on winding up.
- INCB, Report for 2022 (E/INCB/2022/1); CND decision of 2 December 2020 (27–25–1).
- Companies House 15510504 (former Chillin Rooms CIC filing history); [Companies House 17580017](https://find-and-update.company-information.service.gov.uk/company/17580017) (successor Chillin Rooms CIC, active, incorporated 13 November 2026); Ministry of Justice prison unit costs 2024–25; *leafie*, July 2026 (CTA harm-reduction research approach).
- Care Quality Commission, _What is registration?_ — the provider as the legal entity carrying on the regulated activity; the nominated individual; the registered manager's shared legal responsibility; carrying on a regulated activity unregistered is an offence. cqc.org.uk.
- Companies House 16566478 (Me and Ma Clinic Community Interest Company); the company's statement of purpose and articles of association.
- Chillin Rooms record as publicly reported: [*Liverpool Echo*, 24 April 2006](https://www.liverpoolecho.co.uk/news/liverpool-news/cannabis-cafe-man-jailed-year-3520129); [*Daily Mirror*, 12 January 2017](https://www.mirror.co.uk/news/uk-news/sympathy-very-polite-dad-two-9607498); [*Liverpool Echo*, 28 February 2020](https://www.liverpoolecho.co.uk/news/liverpool-news/cheers-court-ex-cannabis-cafe-17835415); [Weed World, 2023](https://www.weedworld.co.uk/blog/post/Exploring-One-Mans-Fight-to-Open-Liverpools-First-Private-Cannabis-Coffeeshop); [The Lead, February 2023](https://thelead.uk/gary-gave-free-cannabis-oil-sick-and-dying-liverpool-judge-gave-him-three-years); [*Liverpool Echo*, 26 February 2024](https://www.liverpoolecho.co.uk/news/liverpool-news/cannabis-martyr-jailed-supplying-drugs-28703837); [*The Post*, Liverpool, March 2024](https://www.livpost.co.uk/gary-youds-kensingtons-cannabis-king/); [*Liverpool Echo*, 28 March 2026](https://www.liverpoolecho.co.uk/news/liverpool-news/citys-cannabis-martyr-whose-one-33654240); [*Liverpool Echo*, 3 May 2026](https://www.liverpoolecho.co.uk/news/liverpool-news/mum-man-repeatedly-sent-prison-33857039); [Reason, 8 August 2026](https://reason.com/2026/08/08/after-2-decades-of-raids-and-prison-stints-liverpools-cannabis-martyr-is-still-fighting-for-freedom/).
