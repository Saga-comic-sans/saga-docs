# Paper, phones and patients carry Algeria's hospital network

*Research report for the DevFest Algiers 2026 hackathon "Resilient Hospital Infrastructure for Algeria". Scope: Algeria only, evidence up to 10 December 2026. This report describes the real-world ecosystem. It does not design software, modules, APIs or databases.*

## Executive summary

Algerian health establishments communicate with each other through about two dozen recurring cases, and almost all of them still run on paper forms, telephone calls and the patient's own family acting as courier. The best-documented case is inter-hospital evacuation. Instruction 007/MSPRH/MIN of 3 September 2006 requires a doctor-to-doctor accord "par tout moyen de communication", the receiving director's consent, a joint fiche d'évacuation, a fiche de réception and registers at both ends ([Tlemcen thesis reproducing the instruction](https://dspace.univ-tlemcen.dz/server/api/core/bitstreams/c16897a3-4745-42d5-b458-08dc0c402e14/content)). A ministerial note of 27 October 2026 adds a permanent transfer officer in every establishment, a duty to reply with reasons, and DSP coordination ([Algérie360](https://www.algerie360.com/transfert-patients-wilayas-ministere-sante/)). The other documented cases are public-health and administrative reporting:

- **MDO notification** goes from clinicians and labs to the SEMEP, then to the DSP, the INSP and the ministry. The rules date from 1990 ([Ait-Mohand 2020](https://asjp.cerist.dz/en/downArticle/506/28/2/232572)).
- **Hospital deaths** must be notified to the état civil within 24 hours, and the sealed medical part of the death certificate goes to the DSP and then the INSP ([Ordonnance 70-20](https://extranet.who.int/cpcd/sites/default/files/public_file_repository/DZA_Algeria_Ordonnance-No-70-20-portant-code-de-l-etat-civil_1970.pdf)).
- **Perinatal transfers** follow a 2025 ministry protocol. It requires prior contact with the receiving maternity and a "dossier de transfert in utero commun au réseau" ([MoH protocol 2025](https://www.unicef.org/algeria/media/2481/file/Protocole%20et%20Procedures%20de%20prise%20en%20charge%20de%20la%20grossesse,%20de%20l'accouchement%20et%20de%20la%20p%C3%A9riode%20post%20natale.pdf.pdf)).

Clinical-support exchanges are known in outline only. These are samples to the Institut Pasteur, blood from CTS, organs through the ANG, medicines from the PCH and exam-only visits. Their request forms and result-return paths were not found in any source.

The documented failures repeat across 28 years of official texts and press:

- patients arriving unannounced, often at night or before weekends;
- transfers made "on prescription alone";
- refusals for "no beds in this service";
- ambulances withheld;
- the Djelfa 2017 refusal chain, in which a mother and baby died after three hospitals;
- MDO under-reporting, with 98% of lab notifications at one CHU arriving more than a week late ([SEMEP CHU Constantine 2024](https://univ-constantine3.dz/wp-content/uploads/2025/08/Bulletin-MDO-2024-SEMEP_CHU-Constantine_030825.pdf)).

On the legal side, Loi 18-11 allows "secret partagé" only within a care team (Art. 169). Loi 18-07 classes health data as sensitive and makes interconnecting public bodies' files subject to ANPDP authorisation. **No text explicitly authorises clinical data sharing between different establishments**, so the current practice of patient-carried paper is also the legally safest one. The national electronic medical record (DME) had a 15 November 2026 deadline, but no source confirms that it now carries data between hospitals.

## Methodology and cutoff

This report synthesises eight research-note files:

- Six notes were written for this question: emergency and perinatal networks; clinical documents exchange; clinical-support exchanges; private and secondary participants; public-health and administrative reporting; and the legal framework for data sharing.
- Two notes came from an earlier session on inter-hospital communication: referral, transfer and evacuation; and the digital-infrastructure landscape.
- A companion report on internal hospital operations was used as background only.

The researchers ran roughly 190 searches and fetches in French, Arabic and English. Primary legal texts were read where reachable:

- **Loi 18-11**, via the MIPH compendium.
- **Loi 18-07**, via a JO reproduction.
- **Ordonnance 70-20.**
- **Instruction 007/2006**, reproduced verbatim in a Tlemcen student thesis.
- **The 2025 perinatal protocol.**
- **The 2014 national carnet de santé.**
- **The 2024 SEMEP MDO bulletin of CHU Constantine.**

The researchers could not reach joradp.dz, sante.gov.dz, protectioncivile.dz or the sites of the ANS, ANG, IPA and PCH. Many press pages refused automated fetches and are known only from search-engine summaries.

**Cutoff and dating.** The cutoff is 10 December 2026. No source dated after 27 November 2026 was found. Many press items are undated in their snippets, so their dates are flagged where they matter.

**Evidence labels**, used throughout:

| Label | Meaning |
|---|---|
| **[DS]** documented, strong | Primary legal or official text read, or several consistent sources |
| **[DL]** documented, limited | One press article, a thesis, a course, an old source, or a self-reported official claim |
| **[SN]** snippet-only | Known from a search-engine summary or a headline; the page was not read |
| **[INF]** inferred | The research team's reasoning; no source states it |

When sources disagree, the disagreement is listed in the "Source conflicts" section rather than resolved.

## Case catalogue: 24 situations that force establishments to talk

The table below lists every inter-establishment case for which at least one Algerian source exists. "Evidence" rates the workflow description, not merely the existence of the case.

| # | Case | Trigger | Parties (sender, receiver, validator) | Information shared | Workflow summary | Legal or normative basis | Evidence |
|---|---|---|---|---|---|---|---|
| 1 | Referral (orientation) to a specialist or hospital consultation | GP or EPSP doctor needs a specialist opinion | GP (public or private) or EPSP sends; hospital consultation desk or specialist receives | Lettre d'orientation naming the specialty; no national template | Patient carries the letter to the desk; reception routes by the specialty on the letter; no counter-referral observed | Loi 18-11 Art. 22 (médecin référent) | DL for the letter; counter-referral not found |
| 2 | Inter-hospital evacuation or transfer (EPSP/EPH to EPH/CHU/EHS) | Sending establishment lacks the specialist or equipment | Evacuating doctor and director send; receiving doctor gives the medical accord; receiving director or duty director gives the binding accord; escort hands over | Fiche d'évacuation: identity, social-security fund and number, clinical information, care given, reason, means, escort. Fiche de réception: arrival time, alive or dead | Phone or any-means accord, then joint fiche, ambulance with escort, fiche de réception, registers at both ends | Instruction 007/2006; Instruction 01/2020 and Note 03/2025 (texts not found); Note of 27 Oct 2026 | DS for the 2006 text; DL for 2026 practice |
| 3 | Out-of-wilaya transfer to Algiers or another CHU | Specialty unavailable in the wilaya | EPH sends; Algiers CHU receives; DSP coordinates; director must justify exceptions in writing the next day (2017) | As case 2, plus the director's justification report | "Official transfer plan"; two beds per service reserved for evacuees (2017); 48 h maximum response for urgent requests (2025) | Instruction reported Jan 2017; ministerial statement Dec 2025 | DL (press) |
| 4 | Private clinic to public hospital (complication) | Clinic cannot manage a complication | Clinic sends; public urgences receives | Under 2006: prior accord, full medical file, countersigned fiche. In practice: none documented | 2006 text requires passage through urgences; the one documented case used a family car and no documents | Instruction 007/2006; Décret 21-136 has no transfer article | DS for the rule; DL for practice |
| 5 | Pre-hospital: Protection civile or SAMU to hospital | Accident, collapse, home emergency | Protection civile (14/1021) or a CHU-based SAMU sends; nearest hospital urgences receives | Not documented; no source says whether crews call ahead | Collect and drop at the nearest hospital; SAMU Alger also does about 50 transfers a day | Decrees 64-129, 76-39, 91-503 (Protection civile); no SAMU decree found | DL/SN |
| 6 | Wilaya regulation centre (Constantine) | Establishment needs a bed in another specialty | Establishments call the DSP-run centre; centre warns the receiving structure | "First information on the patient's state" sent ahead | 24 h phone centre coordinates the transfer | Not stated | SN |
| 7 | Mass-casualty event (ORSEC) | Disaster, bus crash, wildfire | Wali and Protection civile command; hospitals receive; ministry "activates its emergency plan"; DSP reports tolls | Casualty counts and hospital destinations, reported publicly | Victims spread across nearest hospitals, then secondary transfer to Algiers CHU or EHS, sometimes abroad | Decree 85-231 (ORSEC); Law 04-20; no hospital "plan blanc" text found | DS for the frame; DL for events |
| 8 | In-utero (maternal) transfer | Palier 2 maternity meets high-risk criteria | Obstetrician or midwife sends; palier 3/4 maternity team receives | "Dossier de transfert in utero commun au réseau"; carnet de santé (maternity section) | Prior contact with the reference team, then the common file, then transfer "selon les modalités du réseau" | MoH perinatal protocol 2025; Algiers "réseau de la femme gestante" 2018 | DS for the text; template not found |
| 9 | Neonatal transfer | Newborn meets distress or prematurity criteria | Requesting paediatric team sends; receiving doctor must agree | Lettre de liaison, full newborn file, maternal EDTA blood tube, paternal authorisation | Agreement, stabilisation, medicalised transport ("SAMU néonatal" or a medical ambulance), escort | MoH perinatal protocol 2025 | DS for the text; no neonatal SAMU evidenced |
| 10 | North–South jumelage and telemedicine | Southern EPH lacks specialists | Northern CHU teams visit; southern EPH hosts; RT-DZ or the 2026 platform for remote advice | Patient lists for transfer to Algiers; remote case discussion | Missions, local consultations and surgery, lists agreed for transfer | About 20 conventions (2014); Loi 18-11 Art. 316 (care and telemedicine networks by convention) | DL/SN |
| 11 | Air evacuation from the South | Critical patient far from a CHU | Protection civile helicopters, Air Algérie, military air; reference hospitals at Tamanrasset and Touggourt | Not documented | Gathering points in the South, then flight to a northern CHU | Ministerial statement Dec 2025 | DL |
| 12 | Lab sample sent to IPA or a reference lab | Confirmation test unavailable locally (COVID, TB culture, malaria slide) | Hospital sends; IPA or its annex logs and analyses; receiving biologist validates | Paper documentation with legible identity; malaria: slide plus positive-case statement to the INSP | Cold chain at 4 °C; IPA rejects samples without documents; result-return channel unknown | Not found (MDO texts for malaria) | DS for COVID 2020 (WHO); DL for others |
| 13 | Blood products request | Ward needs PSL; establishment has no stock or no CTS | Ward or poste de sang requests from the wilaya or CHU CTS; haemovigilance correspondents report | Request form not found | Not documented; families often recruit donors | ANS (décret 95-108, unverified); private clinics need a CTS convention (21-136 Art. 24) | DL for structure; workflow INF |
| 14 | Haemovigilance reporting | Transfusion incident | Care-establishment correspondent, then CTS correspondent, regional coordinator, ANS | Incident report (form not found) | Chain of correspondents | Not verified | SN |
| 15 | Organ and tissue transplant | Living-donor kidney graft; deceased-donor programme in preparation | Nephrology refers to the authorised CHU; CHU reports to the ANG registers | Not documented | Mostly intra-CHU; deceased-donor allocation not operational | Loi 18-11 Arts 354-367; décret 12-167 (ANG) | DL/SN |
| 16 | Medicine and supply ordering | Stock replenishment | Hospital pharmacy orders; PCH fulfils; PCH and ministry claim stock visibility | Electronic bons de commande | PCH platform (more than 80,000 e-orders by Nov 2023) | PCH mandate | DL |
| 17 | Inter-hospital drug loan (dépannage) | Stock-out at one hospital | Manager or pharmacist asks a "less busy establishment" or a private supplier | Not documented | Informal; no procedure found | None found | DL (2009 press) |
| 18 | Exam-only visit (scanner, MRI, scintigraphy) | Machine absent or broken | Prescriber hands a request to the patient; another public or private centre performs the exam | Exam request; result carried back by the patient (INF) | Patient travels and often pays privately; access sometimes needs "wasta" | None found | DL (mostly undated press) |
| 19 | MDO notification and epidemic alert | Suspected or confirmed listed disease | Clinician or lab, then establishment SEMEP, then DSP, INSP and MoH (DGPPS); WHO for category 2 | Weekly relevé: date, name, age, sex, origin, disease. TB: monthly detailed form. HIV: anonymous code | Weekly synthesis; alerts "par les voies les plus rapides"; sisdz platform with a mandatory new form (2024–25) | Loi 18-11 Arts 38–39, 400; arrêté 179/1990; circulaire 1126/1990; arrêté 133/2013 | DS |
| 20 | Birth declaration | Birth in an establishment | Hospital BE (état-civil unit) or parents, to the APC of the place of birth | Day, time, place, sex, names, parents' details | 5 days general rule; 20 days in the South (2014, secondary) | Ord. 70-20 Arts 61–63; Loi 18-11 Art. 294; Loi 14-08 | DS (5 days) |
| 21 | Death: civil status and cause-of-death statistics | Death in hospital | Director notifies the officier d'état civil within 24 h; family carries papers to the APC; sealed medical part goes to the DSP, then the INSP | Death certificate (décret 16-80 model, WHO-aligned); sealed "A ne pas ouvrir" part | Two parallel flows (administrative and statistical); suspicious death: constat only and authorities informed | Ord. 70-20 Arts 78–82; Loi 18-11 Arts 200, 294; décret 16-80 | DS for the law; DL for the circuit |
| 22 | Maternal death notification and audit | Maternal death in a structure | Establishment, then audit committees | Not found | Mandatory since 2013; about 70% coverage in 2015 | Instruction of 2013 (number not found) | SN |
| 23 | CNAS relations: prise en charge, billing, conventions, TSE | Insured patient's stay; private convention; care abroad | Hospital administration to the CNAS agency or hospital antenna; DAS for the indigent; CNAS national medical commission for TSE | Prise-en-charge request within 48 h; invoice plus confidential medical report for the médecin-conseil; TSE: devis and form SE 352-301 (France) | Mostly lump-sum "forfait hôpitaux"; per-case billing for categories; TSE limited to 5 specialties (2025) | Loi 08-08; décret 11-364; 2019 Franco-Algerian protocol | DL |
| 24 | Vigilance, registries and periodic reports | ADR or incident; cancer case; quarterly period | Practitioner to the CNPM; registry teams to the INSP network; private clinic to the DSP (quarterly and annual) | ADR form (paper or electronic); registry abstracts; activity reports | CNPM immediately for serious ADRs; cancer network coordinated by the INSP; public-sector activity reports undocumented | Loi 18-11 Arts 47, 177, 293; arrêté 22/2014; Décret 21-136 Art. 35 | DL/SN |

Two further participants appear only at the margins and have no documented workflow. CHU Mustapha Pacha opened a haemodialysis unit in its service de médecine pénitentiaire in July 2025, which shows that detainees are treated inside a civilian CHU ([AllAfrica](https://fr.allafrica.com/stories/202507010546.html)) [SN]. Mixed civil–military hospitals under Health ministry supervision exist by presidential decree ([Ennahar](https://www.ennaharonline.com/بوتفليقة-يقر-استحداث-مستشفيات-مختلطة/)) [DL]. Police requisitions and court orders are treated as a legal constraint in the section on sharing rules.

## Detailed workflows: the evacuation circuit is the only fully written one

### Case 2: inter-hospital evacuation under Instruction 007/2006 and the October 2026 note

The 2006 instruction replaced a 1998 text that had required a telex or fax message to the receiving chef de service and a "fiche de liaison et de prise en charge". The 1998 text was replaced because patients were being "ballottés" between hospitals and some were abandoned at the ministry itself. The 2006 rationale also names "dérives graves" [DS]:

- evacuating patients to dodge responsibility;
- an "énigmatique ascension" of evacuations on the eve of weekends;
- conventioned private specialists moving patients to their clinic and back to the public sector when complications arose.

The text cites **97,871 evacuations in 2005, costing about 4 billion DA**, and states that "l'évacuation n'est en aucun cas une orientation" ([Tlemcen thesis](https://dspace.univ-tlemcen.dz/server/api/core/bitstreams/c16897a3-4745-42d5-b458-08dc0c402e14/content)).

| Step | Actor | Action and information | Document or channel | Evidence |
|---|---|---|---|---|
| 1 | Evacuating doctor | Examines the patient and enters the case in the urgences register; decides evacuation because local means are lacking | Urgences register | DS (2006 text) |
| 2 | Evacuating doctor | "Prise en charge et mise en condition" (stabilisation) | Clinical | DS |
| 3 | Evacuating doctor to receiving doctor | Requests the medical accord "par tout moyen de communication", recorded at both ends | Phone in practice (INF); fax still seen in 2016 | DS for the rule; DL for fax |
| 4 | Receiving director (or duty director off-hours) | Gives the binding administrative accord | Not specified | DS |
| 5 | Director, evacuating doctor and/or surveillant médical | Jointly fill the fiche d'évacuation (support 03) with identity, husband's name, social-security fund and number, clinical information, care given, reason, receiving establishment, means and escort | Paper form travels with the patient | DS |
| 6 | Sending establishment | Enters the departure in the registre d'évacuation (support 01): order number, identity, departure time, reason, destination, state, conditioned yes/no | Paper and "support informatisé" | DS |
| 7 | Ambulance with medical or, failing that, paramedical escort | Transports the patient. The 2020 press reports a ban on paramedic-only escorts | Ambulance | DS (2006) vs DL (2020): conflict |
| 8 | Escort | Completes the admission formalities at the receiving end | In person | DS |
| 9 | Receiving director, doctor and/or surveillant | Fill the fiche de réception (support 04): arrival time, state on arrival (alive or dead), sender | Paper | DS |
| 10 | Receiving establishment | Enters the arrival in the registre d'accueil des malades évacués (support 02) | Paper and electronic | DS |

The note of 27 October 2026, signed by Minister Aït Messaoudene and known only through two press reports, overlays four new duties on this circuit ([Algérie360](https://www.algerie360.com/transfert-patients-wilayas-ministere-sante/); [Awras](https://www.awras.com/%d9%88%d8%b2%d8%a7%d8%b1%d8%a9-%d8%a7%d9%84%d8%b5%d8%ad%d8%a9-%d8%aa%d8%b4%d8%af%d8%af-%d8%b4%d8%b1%d9%88%d8%b7-%d8%aa%d8%ad%d9%88%d9%8a%d9%84-%d8%a7%d9%84%d9%85%d8%b1%d8%b6%d9%89-%d9%88%d8%aa%d9%84/)) [DL]:

- The receiving establishment must examine each request on the medical information provided and reply promptly with reasons. It must assess its **overall** capacity, and a lack of beds in one service is no longer a valid ground for refusal.
- Each establishment designates a **permanent officer** for coordinating and exchanging information on transfers.
- The DSP coordinates across wilayas and holds periodic meetings.
- CHUs take complex cases.

The note specifies no form, register, response deadline or channel. A separate ministerial statement of December 2025 set **48 hours as the maximum reply time for urgent requests**. It also announced a digital transfer platform to replace "multiple, poorly coordinated channels" ([Algérie-Eco/APS](https://algerie-eco.com/?p=232269); [Osiris](https://www.osiris.sn/algerie-le-ministere-de-la-sante-lance-la-numerisation-du-processus-de.html)) [DL]. No source confirms the platform is live [UNKNOWN]. An urgences decision reported in July 2025 sets three levels of care (proximity; EPH/EHS; CHU/EHU) and a 48-hour transfer to the right ward with an obligation to accept. Its number and date are unverified ([Akhbar Elsabah](https://akhbarelsabahonline.dz/%D9%87%D9%8A%D9%83%D9%84%D8%A9-%D8%AC%D8%AF%D9%8A%D8%AF%D8%A9-%D9%84%D9%84%D8%A7%D8%B3%D8%AA%D8%B9%D8%AC%D8%A7%D9%84%D8%A7%D8%AA-%D8%A7%D9%84%D8%B7%D8%A8%D9%8A%D8%A9-%D9%81%D8%B1%D8%B2-%D8%A7%D9%84/)) [DL].

```
EPH/EPSP doctor --(phone / "tout moyen")--> CHU doctor  [medical accord]
EPH director  ------------------------------> CHU director / duty director [binding accord]
       |                                              ^
  fiche d'évacuation + register 01                    |
       |                                              |
  ambulance + escort --------------------------> urgences/ward
                                                 fiche de réception + register 02
DSP: coordination and periodic meetings (2026); establishment transfer officer (2026)
```

The only observed register is the CHU Tlemcen UMC register for September–November 2016. Its student authors found "évacuations faxées ou non faxées" and entries "parfois incomplètes". EPH Maghnia (127, 17.3%) and EPH Remchi (119) were the top senders, and cardiology, neurology and trauma were the main reasons ([Tlemcen thesis](https://dspace.univ-tlemcen.dz/server/api/core/bitstreams/c16897a3-4745-42d5-b458-08dc0c402e14/content)) [DL]. The same thesis contains a slide on three-doctor SAMU regulation. Its wording matches French SFMU material, so it is **not evidence of Algerian practice**.

### Cases 3 and 4: out-of-wilaya transfers and private clinics

A January 2017 instruction, reported by Ennahar, banned unjustified transfers out of the home wilaya. It required the director to justify exceptions in a detailed report the next day and reserved two beds per service for evacuees. The stated reason was about **600 patients a day** arriving in Algiers hospitals from other wilayas, often "on prescriptions alone" and without notice ([Ennahar 2017](https://www.ennaharonline.com/نقل-المرضى-إلى-مستشفيات-خارج-مقر-سكناه/)) [DL]. In 2020 the same paper reported that big hospitals required the patient's insurance or hospitalisation card before accepting a transfer ([Ennahar 2020](https://www.ennaharonline.com/مكان-للولادة-وسرير-في-الإنعاش-تمرمد/)) [DL].

For private clinics the rule and the practice diverge. Instruction 007/2006 requires private senders to obtain prior accord, send a complete medical file, have the fiche countersigned by the clinic's medical director, and pass "obligatoirement" through urgences [DS]. Décret exécutif 21-136 of 2021, which governs private establishments, contains **no transfer or evacuation article** ([upgrowth.dz](https://www.upgrowth.dz/reference/decret-executif-n-21-136-du-7-avril-2021-fixant-les-conditions-et-les-modalites)) [DS]. Its links to the public system are vertical:

- quarterly and annual reports to the DSP (Art. 35);
- conventions validated by the DSP (Art. 40);
- a convention with the wilaya blood centre (Art. 24);
- owned ambulances or a convention with an approved private transport operator (Art. 24).

The documented practice is informal. In a 2009 Constantine case, a CHU surgeon steered a patient to his private clinic. When she deteriorated, her son drove her back to the CHU in his own car, with no ambulance and no documents mentioned, and she died ([Echorouk 2009](https://www.echoroukonline.com/%d9%88%d9%81%d8%a7%d8%a9-%d8%a7%d9%85%d8%b1%d8%a3%d8%a9-%d8%a8%d8%b9%d8%af-%d8%a3%d9%86-%d9%87%d8%b1%d9%91%d8%a8%d9%87%d8%a7-%d8%ac%d8%b1%d8%a7%d8%ad-%d9%86%d8%ad%d9%88-%d8%b9%d9%8a%d8%a7%d8%af/amp)) [DL]. A 2008 inspection campaign named public-to-private steering by surgeons working in both sectors as the main violation ([Echorouk 2008](https://www.echoroukonline.com/أوامر-بالغلق-النهائي-للعيادات-الخاصة)) [DL]. Décret 26-202 of May 2026 regulates outside activity by public doctors as an authorisation between the doctor and the employer. It creates **no clinic-to-hospital convention** ([Algérie-Eco](https://algerie-eco.com/2026/05/31/cumul-dactivites-de-nouvelles-regles-pour-les-medecins-enseignants-et-chercheurs/)) [DL].

### Cases 5–7: pre-hospital, regulation and mass casualty

Two pre-hospital layers coexist:

- **Protection civile** (14 or 1021) is the default ambulance service. It collects victims and distributes them to the nearest hospitals ([Wikipedia FR](https://fr.wikipedia.org/wiki/Protection_civile_en_Alg%C3%A9rie)) [DL].
- **CHU-attached SAMU** units exist in some wilayas. SAMU Alger was created in 1995, has seven units, and is reported to do about 50 transfers a day, including inter-hospital transfers ([El Watan 2021](https://www.elwatan.com/regions/centre/alger/samu-dalger-reprise-de-lactivite-habituelle-suite-a-la-baisse-des-cas-de-coronavirus-15-04-2021)) [SN].

No SAMU decree was found. No source describes what information crews pass to the receiving hospital, or whether they call ahead [UNKNOWN].

The only documented "centre de régulation" is run under the Constantine DSP. It is open 24 hours a day and receives dozens of calls daily, mostly from establishments. It "transmits in advance the first information on the patient's state to the receiving structure" ([L'Expression](https://www.lexpressiondz.com/info-en-continu/constantine-un-centre-de-regulation-pour-optimiser-la-prise-en-charge-des-urgences-medico-chirurgicales-352812)) [SN, date unknown]. No source describes a shared bed-availability system as of December 2026 [UNKNOWN].

Mass casualties fall under Decree 85-231 of 1985 on ORSEC plans. The wali chairs the wilaya plan and Protection civile manages it ([FAOLEX](https://faolex.fao.org/docs/pdf/alg78794.pdf)) [DS, via summary]. The observed sequence in recent events runs as follows [DL]:

1. Protection civile distributes victims to the nearest hospitals.
2. The Health ministry "activates its emergency response plan".
3. A receiving CHU improvises triage, as CHU Tizi Ouzou did with burns patients in the 2021 wildfires ([Liberté](https://www.liberte-algerie.com/actualite/enterre-ses-morts-363293)) [SN].
4. Secondary transfers go to Algiers: burns to EHS Douéra, children to Clinique Chaulet. Some patients were then flown abroad ([APS](https://www.aps.dz/sante-science-technologie/126275-incendies-benbouzid-au-chevet-des-enfants-brules-a-la-clinique-pierre-et-claudine-chaulet-a-alger)).
5. The DSP gives public tolls, as the Algiers DSP did after the 31 July 2026 Boumerdès bus crash ([APS](https://www.aps.dz/fr/algerie/actualite-nationale/ms8z28s1-evacuation-des-blesses-vers-les-hopitaux-de-boumerdes-thenia-et-salim-zemirli-a-el-harrach); [Dzair-Tube](https://www.dzair-tube.dz/en/boumerdes-bus-tragedy-hospitals-maintain-full-emergency-mobilisation-as-most-survivors-stabilise/)).

No Algerian "plan blanc" text, casualty-list procedure or hospital-to-DSP capacity reporting was found [UNKNOWN].

### Cases 8–9: the perinatal network has the most precise written protocol

The ministry's DGSSRH protocol "Protocoles et procédures de prise en charge de la grossesse, de l'accouchement et de la période post-natale", 2025 edition, is the most operational inter-establishment text found ([MoH protocol 2025](https://www.unicef.org/algeria/media/2481/file/Protocole%20et%20Procedures%20de%20prise%20en%20charge%20de%20la%20grossesse,%20de%20l'accouchement%20et%20de%20la%20p%C3%A9riode%20post%20natale.pdf.pdf)) [DS for the text; binding status unknown]. It builds on the four-palier Algiers "réseau de la femme gestante", launched by DSP Alger on 5 April 2018:

- palier 1: PMI and polyclinics;
- palier 2: normal delivery, no operating theatre;
- palier 3: theatre and neonatal unit;
- palier 4: high risk.

Sources: [Algérie360/APS 2018](https://www.algerie360.com/reseau-de-femme-gestante-enceinte-de-wilaya-dalger-operationnel-a-partir-de-jeudi/) [DL].

| Step | Actor | Action and information | Evidence |
|---|---|---|---|
| 1 | Palier 1 provider | Follows the pregnancy and records it in the carnet de santé, which has "Patiente référée à … / Résultat référent …" fields and an orientation synthesis for delivery. The woman keeps the booklet and shows it "même dans le cadre d'une urgence" | DS ([carnet 2014](https://www.technet-21.org/media/com_resources/hbr/7556/DZA-CC_61-01-HOME-BASED-RECORD-2014-fra-1083214324-carnet_de_sant_Algrie_2014.pdf); protocol) |
| 2 | Palier 2 team | Identifies criteria for transfer: severe pre-eclampsia, HELLP, placenta praevia with bleeding risk, a fetus at vital risk, under 34 weeks' gestation (SA), partogram past the alert or action line | DS |
| 3 | Obstetrician or midwife | "Prendront contact avec l'équipe de l'établissement de référence pour organiser le transfert in utero" | DS (channel unstated) |
| 4 | Sending team | Prepares the "dossier de transfert in utero commun au réseau" | DS (template not found) |
| 5 | Transport | Only if delivery is not imminent and there is no vital emergency; before 32 SA, transfer to level 3 | DS |

For newborns the protocol requires the following [DS]:

- the **"accord du médecin receveur"** and stabilisation first;
- "transfert médicalisé, SAMU néonatal ou à défaut une ambulance médicalisée";
- a doctor escort for severe cases;
- the full newborn file and a **"lettre de liaison du demandeur à l'intention de l'équipe receveuse"**;
- a maternal EDTA blood tube and paternal authorisation for care.

The carnet's newborn page has matching "Transfert oui/non, motif, modalité, accord du service d'accueil" fields [DS]. No neonatal SAMU was found operating anywhere in Algeria [INF from absence]. Parts of the in-utero section cite France's HAS (2012) [DS].

### Cases 10–11: jumelage, telemedicine and air evacuation

About 20 North–South jumelage conventions were signed on 17 February 2014 ([Algérie360](https://www.algerie360.com/la-sante-au-niveau-des-wilayas-du-sud-le-jumelage-a-la-rescousse/)) [SN]. Under these conventions northern CHU teams travel to southern EPHs, hold consultations and operate. They also draw up patient lists to be agreed for transfer to Algiers ([Ennahar 2017](https://www.ennaharonline.com/نقل-المرضى-إلى-مستشفيات-خارج-مقر-سكناه/)) [DL]. One example is 922 consultations by CHU Tizi-Ouzou at Tamanrasset ([Algérie360](https://www.algerie360.com/sante-jumelage-entre-le-chu-de-tizi-ouzou-et-lhopital-de-tamanrasset-922-consultations-effectuees/)) [SN].

Telemedicine was layered on top, starting with the RT-DZ network launched on 5 April 2016, which linked 5 CHUs and 12 EPHs ([Algérie360](https://www.algerie360.com/le-reseau-de-telemedecine-rt-dz-officiellement-lance-en-algerie/)) [DL]. In April 2026 a remote-file, telemedicine and teleradiology platform was reported complete ([Radio Algérie](https://news.radioalgerie.dz/fr/node/83547)) [DL]. No source documents a request form, a response deadline, or where a remote opinion is recorded [UNKNOWN]. Air evacuation uses Protection civile helicopters, Air Algérie and, in extreme cases, military aircraft, with gathering points in the South ([Algérie-Eco/APS](https://algerie-eco.com/?p=232269)) [DL].

### Cases 12–18: clinical-support exchanges are known only in outline

**Lab samples.** The best-documented flow is from COVID-19 in 2020 ([WHO AFRO](https://afro.who.int/news/algerias-main-lab-anchors-covid-19-response)) [DS]:

- The referral hospital took samples and sent them to the IPA at 4 °C, upright in a rack, within a time limit.
- Each sample needed "the right documentation" with legible identity. The IPA rejected undocumented samples (about 0.1%) and logged each sample on arrival.
- Four provincial labs were later designated as IPA-supervised referral labs.

Results took up to 15 days at the mid-2020 peak ([Le360](https://afrique.le360.ma/algerie/politique/2020/07/23/31244-algerie-covid-19-plus-de-tests-pcr-disponibles-une-attente-de-15-jours-pour-les-resultats-31244/)) [DL]. No source names the channel used to return results [UNKNOWN].

For malaria, labs send a statement of positive cases to the INSP and the slide to the INSP parasitology lab for confirmation. HIV cases are declared under an anonymous code ([Ait-Mohand 2020](https://asjp.cerist.dz/en/downArticle/506/28/2/232572)) [DL]. The IPA is the TB reference lab for culture and drug-susceptibility testing ([Pasteur Network](https://pasteur-network.org/who-we-are/our-network/institute/institut-pasteur-dalgerie)) [SN]. No source covers anatomopathology, toxicology or public-to-private lab subcontracting [UNKNOWN].

**Blood.** A 2014 article snippet describes the haemovigilance structure: correspondents in each transfusion establishment and each care establishment, a security committee, a regional coordinator and the ANS ([EM-Consulte](https://www.em-consulte.com/article/932921/resume/hemovigilance)) [SN]. No source shows the actual request flow between establishments or the form used. Press describes reagent shortages and families being made to find donors ([TSA](https://www.tsa-algerie.com/penuries-rarete-des-donneurs-manque-de-materiel-dans-les-coulisses-des-centres-de-transfusion-sanguine-dalger/)) [SN].

**Organs.** Loi 18-11 Arts 354–367 cover removal and transplant ([Univ. Tlemcen course](https://elearn.univ-tlemcen.dz/mod/resource/view.php?id=47446)) [SN]. Activity is almost entirely intra-CHU living-donor kidney grafts, 244–268 a year in 2016–2018, with zero deceased-donor grafts ([ANG 2019](https://www.agence-biomedecine.fr/IMG/pdf/etat_des_lieux_2019_du_prl_et_de_la_greffe_-_algerie.pdf)) [SN]. In June 2026 the minister said the ANG was working with approved centres to launch deceased-donor grafts ([AllAfrica](https://fr.allafrica.com/stories/202606150204.html)) [DL].

**Medicines.** The PCH had fulfilled more than 80,000 electronic bons de commande by November 2023 ([Algérie-Eco](https://algerie-eco.com/2023/11/11/numerisation-de-la-pch-plus-de-80000-bons-de-commandes-electroniques-honores/)) [DL]. It claims a platform that gives it and the ministry visibility of hospital stocks ([AllAfrica 2025](https://fr.allafrica.com/stories/202508150073.html)) [DL]. The only trace of inter-hospital dépannage is from 2009: managers bought small quantities "from less busy establishments" after PCH orders went unanswered for 5–6 months ([Algérie360 2009](https://www.algerie360.com/penurie-de-medicaments-dans-les-hopitaux/)) [DL, historical].

**Exam-only visits.** When scanners or MRIs are down, patients are sent to other public hospitals or private centres, carrying their prescriptions and paying themselves ([Algérie360 Tizi Ouzou](https://www.algerie360.com/tizi-ouzou-des-scanners-sommeillent-dans-les-hopitaux/); [Algérie360 Constantine](https://www.algerie360.com/constantine-lirm-encore-en-panne-le-chu-aussi/)) [DL, undated]. A member of parliament denounced the "wasta" needed to get MRI slots ([Awras](https://www.awras.com/%d9%86%d8%a7%d8%a6%d8%a8-%d8%a8%d8%b1%d9%84%d9%85%d8%a7%d9%86%d9%8a-%d9%8a%d8%ab%d9%8a%d8%b1-%d9%82%d8%b6%d9%8a%d8%a9-%d8%a7%d9%84%d9%88%d8%b3%d8%a7%d8%b7%d8%a9-%d9%81%d9%8a-%d8%a7%d9%84%d9%85%d8%b3/)) [DL].

### Case 19: MDO notification is the most codified reporting chain

| Step | Actor | Action and information | Channel | Evidence |
|---|---|---|---|---|
| 1 | Any doctor (public or private) or lab head | Declares a suspected or confirmed case "sans délais" (Art. 39; fine of 20,000–40,000 DA, Art. 400) | Paper relevé or fiche; sisdz form (2024+) | DS |
| 2 | Same | Routine: weekly relevé (date, name, age, sex, geographic origin, disease) to the SEMEP of the competent EPSP, or the CHU's own SEMEP | Paper | DL |
| 3 | CHU unit director | Collects relevés daily; sends copies to the CHU directorate and the territorial structure; sends "néant" if there are no cases | Paper | DL (1990 arrêté via a 2025 course) |
| 4 | SEMEP | Validates the data, investigates in the field, sends a weekly synthesis to the DSP, the INSP and the ministry (DGPPS) | Paper or platform | DL |
| 5 | DSP | Produces a monthly situation report and bulletin; checks that public and private establishments declare | — | DL |
| 6 | INSP | Centralises the data, publishes the monthly REM, advises the ministry | — | DL |
| 7 | Ministry | Takes risk decisions; notifies WHO of category-2 diseases | — | DL |
| Alert | Doctor or lab | Uses "les voies de communication les plus rapides" for any of: a new disease; 5 or more cases of certain diseases in one commune in one week; 2 meningitis cases; a single case of polio, diphtheria, malaria, cholera, anthrax or plague | Phone or fax (INF) | DL |

Sources: [Ait-Mohand 2020](https://asjp.cerist.dz/en/downArticle/506/28/2/232572); [Constantine course 2025](https://facmed.univ-constantine3.dz/wp-content/uploads/2025/11/5AMD-Surveillance-MDO.pdf); [SEMEP CHU Constantine bulletin 2024](https://univ-constantine3.dz/wp-content/uploads/2025/08/Bulletin-MDO-2024-SEMEP_CHU-Constantine_030825.pdf).

### Cases 20–22: civil status and vital statistics

Under Ordonnance 70-20, births are declared within **five days** to the officier d'état civil of the place of birth [DS]. Doctors and midwives present at the birth are declarants when the parents are absent (Art. 62) [DS]. In practice the hospital BE's état-civil unit declares births to the APC ([UMMTO BE mémoire](https://dspace.ummto.dz/server/api/core/bitstreams/4e768af0-bc1d-4a15-8c57-741f2d63e9ad/content)) [DL].

Deaths follow two parallel flows:

- **Administrative flow.** For deaths in hospital, the director must give notice to the officier d'état civil "dans les 24 heures" and keep a register (Art. 81) [DS]. The family carries the constat, the non-contagion certificate and the declaration to the APC to obtain the death act and the burial permit [DL].
- **Statistical flow.** The certificate model set by décret 16-80 (2016) has a sealed "A ne pas ouvrir" part. That part goes to the wilaya DSP and then to the INSP's cause-of-death unit ([Algérie360 2017](https://www.algerie360.com/tlemcen-du-nouveau-pour-le-certificat-de-deces/)) [DL].

Maternal deaths have been mandatorily notified and audited since 2013, but notification coverage was estimated at only about 70% in 2015 ([UNFPA](https://algeria.unfpa.org/en/node/45763)) [SN]. The DME's designers say hospital servers link directly to the Interior Ministry's civil-status database ([Radio Algérie, 14 Jul 2026](https://news.radioalgerie.dz/ar/node/90382)) [DL]. No source shows an electronic birth or death notification actually flowing [UNKNOWN].

### Cases 23–24: CNAS, care abroad, vigilance and registries

**CNAS funding and billing.** Public hospitals are funded mainly by the state budget plus an annual lump-sum "forfait hôpitaux" from social security. Case-level flows also exist. At CHU Tizi-Ouzou, the administration lodges a prise-en-charge request within 48 hours with the CNAS agency or the hospital antenna, or with the DAS for indigent patients. Invoices go monthly with a confidential medical report for the médecin-conseil ([UMMTO BE mémoire](https://dspace.ummto.dz/server/api/core/bitstreams/4e768af0-bc1d-4a15-8c57-741f2d63e9ad/content)) [DL].

**Care abroad (TSE).** TSE goes through the CNAS national medical commission and was restricted to five specialties in February 2025 ([ObservAlgérie](https://observalgerie.com/2025/02/23/societe/algerie-baisse-transferts-patients-a-letranger-soins/)) [SN]. For France, the receiving hospital sends a devis, and form SE 352-301 materialises CNAS agreement ([CLEISS](https://www.cleiss.fr/actu/2019/1902-acces-soins-algeriens.html)) [SN].

**Private conventions.** CNAS contracts private providers for dialysis, interventional cerebro-vascular surgery (avenant of March 2025), paediatric radiotherapy and maternity ([Algérie-Eco 2025](https://algerie-eco.com/2025/03/01/convention-cnas-cliniques-privees-les-actes-de-chirurgie-cerebro-vasculaire-desormais-couverts/)) [DL]. In these conventions information flows from the provider to CNAS, not to the referring hospital [INF].

**Pharmacovigilance.** Reports go to the national CNPM, "immédiatement" for serious or unexpected effects, on paper or electronically ([Sétif course](https://csricted.univ-setif.dz/2/ProgrammeCours/18.03.pharmacovigilance.pdf)) [SN].

**Cancer registries.** The cancer-registry network, institutionalised by arrêté 22 of 2014 and coordinated by the INSP, recorded 56,319 new cases for 2023 ([Radio Algérie](https://news.radioalgerie.dz/fr/node/73122)) [SN]. How hospitals feed it is undocumented.

## Channels in practice, and 28 years of the same failures

### Five channels carry inter-establishment information

**The patient or family as courier** [INF, strongly implied]. Lettres d'orientation, results, imaging and discharge papers travel in the patient's hands. The DG of Information Systems framed the DME as letting a patient consult their file "from any health facility in the country without carrying paper records" ([Radio Algérie, 14 Jul 2026](https://news.radioalgerie.dz/ar/node/90382)) [DL]. That framing is an official acknowledgement that patients carry paper today. The carnet de santé is the only nationally standardised, patient-held record that crosses establishments, and it covers only mothers and children. It has no NIN or Chifa field ([carnet 2014](https://www.technet-21.org/media/com_resources/hbr/7556/DZA-CC_61-01-HOME-BASED-RECORD-2014-fra-1083214324-carnet_de_sant_Algrie_2014.pdf)) [DS].

No national template was found for the lettre d'orientation, the compte rendu d'hospitalisation, the lettre de liaison or the compte rendu opératoire. No Algerian text obliges a hospital to send a discharge summary to the referring doctor [UNKNOWN; full-text search of Loi 18-11 found none].

**The ambulance escort** carries the fiche d'évacuation [DS for the rule].

**Telephone** is the only real-time channel implied by the texts ("tout moyen de communication", 2006; the Constantine centre's "calls") [INF]. **Fax** appears in the 1998 rule and the 2016 Tlemcen register [DL]. **WhatsApp or Viber groups** between doctors of different establishments are not documented in any Algerian source. Treat their use as a hypothesis to test in interviews, not a finding.

**Paper relevés and sealed envelopes** carry public-health reporting (MDO, death certificates) [DS/DL]. The sisdz.sante.gov.dz platform is being rolled out alongside them [DL].

**Electronic platforms** are announced or partial:

- PCH e-orders [DL];
- the DME. Circular 99 of 19 July 2026 set 10 regional hubs ([Elwassat](https://elwassat.dz/211267-2/)), and a 15 November 2026 deadline was set for public establishments ([Ouest Tribune](https://ouest-tribune.dz/activation-du-systeme-de-dossier-medical-electronique-dans-les-hopitaux-le-15-novembre-fixe-comme-date-butoir/)) [DL];
- the December 2025 transfer platform [DL];
- the April 2026 telemedicine platform [DL];
- a fibre push. The minister was still urging hospitals on 22 October 2026 to "complete" their fibre connections ([APS](https://www.aps.dz/fr/algerie/sante-et-environnement/mvjs9dgl-le-ministre-de-la-sante-souligne-la-necessite-de-parachever-le-raccordement-des-services-hospitaliers-a-la-fibre-optique-avant-le-15-novembre)) [DL].

No source dated after 15 November 2026 reports whether the DME deadline was met. **No source shows a result, image or discharge summary moving electronically between two hospitals** [UNKNOWN]. As late as October 2025, CHU Mustapha listed interconnection with other capital facilities as a future plan ([Horizons](https://www.horizons.dz/2025/10/horizons-dz-societe-le-chu-mustapha-pacha-a-lere-numerique/)) [DL]. The Ministry's own trade-press coverage names network cuts as a risk: "la circulation des données médicales s'arrête net au guichet" ([IT Mag](https://www.itmag.dz/2026/10/13/hopital-numerique-br-le-coup-de-grace-au-dossier-papier/)) [DL].

### Documented failures

| Year | Failure | Source | Evidence |
|---|---|---|---|
| 1998 | Patients "ballottés" between hospitals; some abandoned at the ministry | Instruction 03/1998 via the [Tlemcen thesis](https://dspace.univ-tlemcen.dz/server/api/core/bitstreams/c16897a3-4745-42d5-b458-08dc0c402e14/content) | DS |
| 2005–06 | Evacuations to shed responsibility; peaks before weekends; private-to-public "re-evacuation" of complications | Instruction 007/2006, same source | DS |
| 2006 | Bouira: a director refused an ambulance for about 16 h; the dialysis patient died after police and prosecutor intervened | [Echorouk](https://www.echoroukonline.com/%d9%88%d9%81%d8%a7%d8%a9-%d9%85%d8%b1%d9%8a%d8%b6-%d9%81%d9%8a-%d8%ad%d8%a7%d9%84%d8%a9-%d9%85%d8%b3%d8%aa%d8%b9%d8%ac%d9%84%d8%a9-%d8%a8%d8%b9%d8%af-16-%d8%b3%d8%a7%d8%b9%d8%a9-%d9%85%d9%86-%d8%a7/amp) | DL |
| 2009 | PCH orders unanswered for 5–6 months; dépannage from other establishments | [Algérie360](https://www.algerie360.com/penurie-de-medicaments-dans-les-hopitaux/) | DL |
| 2009 | Clinic complication returned to the CHU by family car | [Echorouk](https://www.echoroukonline.com/%d9%88%d9%81%d8%a7%d8%a9-%d8%a7%d9%85%d8%b1%d8%a3%d8%a9-%d8%a8%d8%b9%d8%af-%d8%a3%d9%86-%d9%87%d8%b1%d9%91%d8%a8%d9%87%d8%a7-%d8%ac%d8%b1%d8%a7%d8%ad-%d9%86%d8%ad%d9%88-%d8%b9%d9%8a%d8%a7%d8%af/amp) | DL |
| 2010 | Oran: a polyclinic "n'a pas le numéro du SAMU"; families carry patients between facilities | [Algérie360](https://www.algerie360.com/la-sante-toujours-malade-humanisation-des-urgences-une-chimere/) | DL |
| 2016 | Tlemcen register: "faxed or not faxed" evacuations; incomplete entries | Tlemcen thesis | DL |
| 2017 | Djelfa: a woman in labour refused or not admitted at three EPHs; mother and baby died; staff detained | [Algérie360](https://www.algerie360.com/conclusion-de-lenquete-sur-le-deces-de-la-parturiente-a-djelfa-le-mari-na-pas-refuse-que-sa-femme-soit-examinee-par-un-medecin-homme/); [L'Expression](http://www.lexpressiondz.com/actualite/272854-l-affaire-se-complique.html) | DL |
| 2017 | About 600 patients a day arriving in Algiers; transfers "on prescription alone" without notice | [Ennahar 2017](https://www.ennaharonline.com/نقل-المرضى-إلى-مستشفيات-خارج-مقر-سكناه/) | DL |
| 2017 | About 90% of parturientes at CHU Constantine come from neighbouring wilayas; "transferts abusifs" | [Algérie360](https://www.algerie360.com/maternite-de-constantine-pres-de-90-des-parturientes-proviennent-des-wilayas-voisines/) | SN |
| 2020 | Night transfers, no pre-notice, paramedic-only escorts, insurance card demanded | [Ennahar 2020](https://www.ennaharonline.com/مكان-للولادة-وسرير-في-الإنعاش-تمرمد/) | DL |
| 2020 | COVID PCR results delayed 7–15 days by IPA overload | [Le360](https://afrique.le360.ma/algerie/politique/2020/07/23/31244-algerie-covid-19-plus-de-tests-pcr-disponibles-une-attente-de-15-jours-pour-les-resultats-31244/) | DL |
| 2021 | Minister condemns refusals and transfers for "lack of beds" | [Awras](https://www.awras.com/%d9%88%d8%b2%d9%8a%d8%b1-%d8%a7%d9%84%d8%b5%d8%ad%d8%a9-%d9%8a%d8%b1%d9%81%d8%b6-%d8%aa%d8%ad%d9%88%d9%8a%d9%84-%d8%a7%d9%84%d9%85%d8%b1%d8%b6%d9%89-%d8%a8%d9%8a%d9%86-%d8%a7%d9%84%d9%85%d8%b3%d8%aa/) | DL |
| 2021 | Burns victims "se meurent dans l'indifférence" awaiting transfer abroad | [Liberté](https://www.liberte-algerie.com/actualite/a-quand-leur-transfert-a-l-etranger-365421) | SN |
| 2024 | CHU Constantine MDO: 15 of 28 services notify; 98% of lab notifications more than a week late; 32% of hepatitis notifications missing the wilaya | [SEMEP bulletin](https://univ-constantine3.dz/wp-content/uploads/2025/08/Bulletin-MDO-2024-SEMEP_CHU-Constantine_030825.pdf) | DS (institutional) |
| 2025 | Transfer requests via "multiple, poorly coordinated channels" | [Osiris](https://www.osiris.sn/algerie-le-ministere-de-la-sante-lance-la-numerisation-du-processus-de.html) | DL (secondary paraphrase) |
| 2026 | The ministry again forbids refusals for "no beds in this service" | [Algérie360](https://www.algerie360.com/transfert-patients-wilayas-ministere-sante/) | DL |

The pattern matters more than any single row. The same four complaints recur in ministerial texts of 1998, 2006, 2017, 2021 and 2026: unannounced arrivals, refusals on bed grounds, prescription-only transfers and missing escorts. Each new instruction restated the rule rather than changing the information channel. That supports a cautious inference: **the failure point is the information hand-off and acceptance step, not the absence of rules** [INF]. A second inference follows from the Djelfa chain. That case began as an internal garde-escalation failure: no gynaecologist was on duty and the duty director was not called. It became an inter-establishment refusal cascade with no documented call between hospitals ([Algérie360](https://www.algerie360.com/conclusion-de-lenquete-sur-le-deces-de-la-parturiente-a-djelfa-le-mari-na-pas-refuse-que-sa-femme-soit-examinee-par-un-medecin-homme/)) [DL for facts; INF for the reading].

## Legal constraints: sharing is allowed for teams and duties, silent for establishments

### Secret médical under Loi 18-11, the déontologie code and the Code pénal

Loi 18-11 Art. 24 makes secrecy cover "l'ensemble des informations parvenues à la connaissance des professionnels de santé". It can be lifted only in three ways: by express legal exception, by the competent court, or for minors and incapables at the request of a spouse, parent or legal representative. Art. 25 allows the family to be informed in a grave prognosis unless the patient objects. **Art. 169 is the only statutory "secret partagé" clause**: information reaching one member of a care team "doivent être partagées par l'ensemble des membres dans l'intérêt médical du malade" ([MIPH compendium of Loi 18-11](https://www.miph.gov.dz/fr/wp-content/uploads/2025/08/receuil-fr-f.pdf)) [DS]. Art. 417 refers breaches to Code pénal Art. 301, which provides 1–6 months' imprisonment and a fine. The amount, 500–5,000 DA in a teaching source, may be outdated ([Annaba course](https://docs.google.com/document/d/1kWRL5okcV5LRbOBtEd6ErCSONmfogk-m/export?format=pdf)) [DS for the rule; DL for the amount]. The déontologie code (décret 92-276), Arts 36–41, makes secrecy binding on doctors and their auxiliaries and survives the patient's death "sauf pour faire valoir des droits" [DL, verbatim via a course].

The statutory duties that override secrecy for inter-establishment or authority reporting are all in Loi 18-11 [DS]:

| Duty | Article |
|---|---|
| MDO declaration | Art. 39 |
| Registers of certain non-communicable diseases "dans le respect du secret médical" | Art. 47 |
| Pharmacovigilance, materiovigilance and toxicovigilance | Art. 177 |
| Obeying public-authority requisitions (sanction under Art. 418 and CP 187 bis) | Art. 178 |
| Constat only for suspicious deaths, with authorities informed | Art. 200 |
| Data for epidemiological enquiries and health statistics | Art. 293 |
| Births and deaths to the commune | Art. 294 |
| Care or telemedicine networks between establishments by cooperation convention | Art. 316 |

The DME rests on Art. 26 ("dossier médical unique au niveau national", modalities "fixées par voie réglementaire") and Art. 292, which requires establishments to keep a computerised single record and protect its confidentiality. **No implementing decree was found for Art. 26, Art. 292 or Art. 445 (retention)**. The national digital-health agency created in 2022 was dissolved by décret 26-100 in February 2026 ([Algérie360](https://www.algerie360.com/dissolution-de-lagence-nationale-de-la-numerisation-en-sante-le-ministre-officialise-la-decision/)) [DL].

**No article gives patients a right to a copy of their record, or obliges a hospital to send a discharge summary to another doctor.** The patient's legal route to their own data is Loi 18-07 Art. 34 [DS, negative finding from full-text search].

### Loi 18-07 as amended by Loi 25-11, and the ANPDP

Loi 18-07 (2018) defines health data as "données sensibles" (Art. 3) and prohibits their processing (Art. 18) except in five cases ([Loi 18-07 JO n°34](https://fhc.univ-boumerdes.dz/wp-content/uploads/2026/07/loi_18-07_fr.pdf)) [DS]:

- essential public-interest legal functions;
- express consent;
- a legal provision;
- ANPDP authorisation;
- vital interests where the person cannot consent.

Several other articles constrain sharing between establishments [DS]:

| Article | Rule |
|---|---|
| Art. 7 | Communication to a third party needs prior consent, unless a legal obligation, vital interest or public-interest mission applies |
| Art. 12 | Every processing operation needs prior declaration to, or authorisation from, the ANPDP |
| Art. 14 | The declaration must list recipients and interconnections |
| Art. 19 | **Interconnecting files of public bodies with different public-interest purposes needs ANPDP authorisation; silence for 2 months means rejection (Art. 20)** |
| Arts 38–39 | Security measures and written contracts with processors |
| Arts 44–45 | Transfer abroad needs ANPDP authorisation; a derogation covers "prévention, diagnostic ou traitement d'affections médicales" |
| Art. 57 | Processing sensitive data unlawfully: 2–5 years and 200,000–500,000 DA |
| Art. 67 | Unlawful transfer abroad: 1–5 years and 500,000–1,000,000 DA |

The hospital–CNAS–civil-status linkage that the DME designers describe would fall under Art. 19 [INF]. Art. 5 excepts individual therapeutic follow-up and insurance reimbursement or control from the health-research regime. Whether it exempts them from the whole law is ambiguous [INF].

Loi 25-11 of 24 July 2025 adds three duties for every controller: a mandatory DPO, a processing register and an automated access log ([UpGrowth digest](https://www.upgrowth.dz/journal-officiel/loi-25-11-delegue-protection-donnees-personnelles)) [DL, official text not read]. Each EPH, EPSP and CHU is a separate legal person, so each is a separate controller with these duties [INF].

The ANPDP was installed in August 2022 and opened its declaration portal in August 2023 ([Osiris/APS](https://www.osiris.sn/Algerie-Lancement-du-portail.html)) [DL]. It issued a call for interconnection-authorisation applications in January 2025 ([AllAfrica](https://fr.allafrica.com/stories/202501290119.html)) [SN]. **No published ANPDP authorisation of the DME or any hospital system was found** [UNKNOWN].

### What the law implies for each channel

| Channel or case | Legal footing | Assessment |
|---|---|---|
| Doctor-to-doctor transfer accord, fiche d'évacuation | Art. 169 team sharing (if the receiving doctor joins the care); ministerial instructions | Workable but not explicit [INF] |
| Discharge summary or result to another establishment or private GP | No statute; patient consent (18-07 Arts 7, 18) is the safe basis | Patient-carried paper sidesteps the question [INF] |
| MDO, deaths, births, vigilance, registries | Explicit statutory duties (Arts 39, 47, 177, 293, 294) | Clear [DS] |
| Police | Requisition (Art. 178) or court order (Art. 24) only | Clear for the formal route [DS]; ITT-certificate practice not verified |
| CNAS médecin-conseil | Billing report "confidentiel"; 18-07 Art. 5 mention; déontologie Arts 90–94 reportedly cover the médecin contrôleur | Partial [DL/SN] |
| Private insurers | No statutory access; consent or the patient hands over documents | [INF] |
| Messaging apps carrying identifiable images | Sensitive data to a third-party processor, possibly abroad (Arts 18, 39, 44) | Outside the framework; no enforcement case found [INF] |
| National DME cross-establishment view | Art. 26/292 duty plus 18-07 formalities; no access-rights text | Unsettled [INF] |
| E-signed documents | Loi 15-04 Art. 8: only a qualified e-signature equals a handwritten one | [DL] |

## Source conflicts (listed, not resolved)

| # | Topic | Version A | Version B (and C) |
|---|---|---|---|
| 1 | Escort on evacuation | Doctor, or "à défaut" a paramedic (Instruction 007/2006) | Ministry banned paramedic-only escorts (Ennahar 2020) |
| 2 | Emergency numbers | Protection civile 14 vs 1021 | SAMU 16, 115, 3016 or landlines in lay sources; no source for 1548, 1555 or "El Hayat"; none official |
| 3 | Boumerdès crash, 31 Jul 2026 | 27 dead, 39 injured (Health Minister) | 25 and 44 (Protection civile); 28 and 41 (Dzair-Tube) |
| 4 | Djelfa death date | 27 Jul 2017 (Algérie360) | 26 Jul 2017 (search summary); the husband-refusal story is contradicted by the inquiry leak |
| 5 | Maternity levels | Palier 1–4 (Algiers 2018; 2025 protocol) | Niveau I–III (same 2025 protocol, HAS-derived sections) |
| 6 | Maternal mortality per 100,000 | 35.9 routine vs 48.5 (2019 survey) | 57.7 (2017), 70 to 60.3 (2017–23), 40 (2024) |
| 7 | MDO list update | Arrêté 133/2013 plus circulaire 01/2014, 47 diseases | "Décret exécutif 2020" (2025 course); "décret 22-250 of 30 Jun 2022" (snippet, unverified) |
| 8 | Birth declaration delay | 5 days general rule (1970, unchanged) | 10 days South (1970), 20 days South (2014, secondary); "3" and "60" days have no textual support; holiday rule Sunday (1970) vs Friday (Interior Ministry) |
| 9 | CNAS share of hospital budgets | About 40% | About 16% (2013 data) |
| 10 | DME scope | "Près de 1,000 établissements, 58 wilayas" (IT Mag, Oct 2026) | 69 wilayas (circular 99, Jul 2026); "2,599 connected" or ">2,500" (unconfirmed) |
| 11 | DME timeline | "Summer 2026", then 3 months from 19 Jul | 15 Nov 2026 (Sep communiqué); "end of 2026" (IT Mag) |
| 12 | Health identifier | "Numéro d'identification national" (Feb 2024) | NIN directly (Jul 2026); "NIS adossé au NIN", 12 digits (Oct 2026) |
| 13 | Hospital fibre | "All" establishments connected (undated Osiris) | Minister urging completion on 22 Oct 2026 |
| 14 | Medicine shortages | PCH and ministry: "no shortage" (Aug 2025) | Press on persistent shortages; 2009 unanswered orders |
| 15 | PCH real-time stock tracking | "Zoom" app in use (single source) | Platform still to be set up (Nov 2024 announcement) |
| 16 | Activité complémentaire | Ended by Loi 18-11 (Maghreb Emergent) | Ban dropped from draft (TSA); regulated again by décret 26-202 (2026); scope and geography of 26-202 differ between summaries |
| 17 | Loi 25-11 breach notification and DPIA | General obligations (Algérie360) | Limited to the police and justice title (UpGrowth) |
| 18 | ANPDP installation | 11 Aug 2022 | 30 Aug 2022 (oath report) |
| 19 | Digital-health agency creation | 2022 (décret 22-251) | "2023" in some press |
| 20 | Code pénal Art. 301 fine | 500–5,000 DA (course) | Possibly revised later; not verified |
| 21 | 27 Oct 2026 note number | "02" (Awras) | No number (Algérie360) |
| 22 | SAMU transfer regulation | Three-doctor SAMU model in the Tlemcen thesis slide | The slide wording is French SFMU material; no Algerian evidence that SAMU regulates transfers |
| 23 | Décret 26-359 date | 10 Nov 2026 (TSA) | 15 Nov 2026 (another summary) |

One earlier conflict is resolved by primary text. The duty to keep the medical record up to date is in **Loi 18-11 Art. 177** and falls on the praticien médical. The earlier notes had attributed it to Art. 181 because the two-column JO layout was read across columns ([MIPH compendium](https://www.miph.gov.dz/fr/wp-content/uploads/2025/08/receuil-fr-f.pdf)).

## Gaps and questions for field interviews

**Texts the team never saw.** The team never saw the original texts of Instruction 01 of 10 January 2020, Note 03 of 14 September 2025, the January 2017 instruction, the 27 October 2026 note, or the July 2025 urgences decision. It also never saw the 2013 maternal-death instruction, décret 16-80's annex, arrêté 22/2014, or the official text of Loi 25-11. No templates were found for:

- the lettre d'orientation;
- the lettre de liaison or compte rendu d'hospitalisation;
- the dossier de transfert in utero;
- the blood-product request form;
- the IPA request sheet;
- drug-loan (cession) documents;
- the sisdz MDO form;
- private ambulance documents.

**Things no source measures.** No source measures refusal rates, delays, repeated exams, lost documents, the share of patients arriving without documents, or post-deadline DME coverage. No source documents a counter-referral practice, a bed-availability tool, a SAMU decree, a "plan blanc", inter-establishment garde rosters, anatomopathology or toxicology referrals, the HLA typing circuit, or any ANPDP decision on health systems.

The questions below are grouped by who can answer them. Each targets a gap that no document closed.

| Interviewee | Questions |
|---|---|
| CHU urgences doctor and duty director (receiving end) | How does a transfer request arrive today: phone, fax, WhatsApp or the new platform? Who accepts, and is the accord written down? Are the registre d'accueil and the fiche de réception still used? Can we photograph blank copies? What share of evacuees arrive unannounced or without a fiche? What are the usual refusal reasons since the 27 Oct 2026 note? |
| EPH or EPSP doctor and director (sending end) | How do you find a bed: personal contacts, the DSP or a regulation centre? Who holds the ambulance keys at night? Who escorts, and does a doctor always go? What do you send with the patient, and do you ever get a report back? |
| Newly designated transfer officer and DSP coordinator | What is your title and profile (administrative or medical)? Which channel do you use? Do you track requests and answers? How often do DSP coordination meetings happen, and what is shared there? |
| SAMU Alger regulation room; Constantine DSP regulation centre | What information do you collect and pass to the receiving hospital? Do you see bed availability? What is your legal basis and number? Do Protection civile crews call ahead? |
| Palier 2 maternity midwife and obstetrician; palier 3/4 receiving team | What does the "dossier de transfert in utero commun" look like? Who is called, and how? Does a neonatal SAMU or medical ambulance exist locally? How is a refusal handled? |
| Hospital lab biologist; IPA reception | Which form goes with a sample to the IPA or a CHU lab (TB, anatomopathology, toxicology)? How do results come back, and how long do they take? Do urgent positives get a phone call? |
| Hospital pharmacist | Is there a bon de cession for drug loans between hospitals? Who authorises it? Does the PCH platform show other hospitals' stock? |
| CTS or poste de sang staff, haemovigilance correspondent | What is the blood-product request form? How is blood ordered from another establishment's CTS? How are incidents reported to the ANS? |
| SEMEP epidemiologist | What share of declarations now go through sisdz? Do DSP and INSP still receive paper? How are alerts transmitted in practice? |
| Bureau des entrées (état civil, CNAS) | How and when are births and deaths sent to the APC? Who carries the sealed death-certificate envelope? What goes to CNAS per patient? |
| Hospital DSI or DME officer | Did the establishment go live by 15 Nov 2026? Can a user see entries made by another establishment? What happens during network cuts? Was the system declared to the ANPDP? Has a DPO been named? |
| Doctors across sites (anonymous) | Do you share ECGs, CT images or cases by WhatsApp, Viber or Telegram with colleagues elsewhere? With or without patient identifiers? |
| Private clinic medical director | Which document goes with a complication sent to a public hospital? Is the 2006 fiche ever used? What do the DSP reports under Art. 35 contain? |

## Conclusion

The Algerian ecosystem has rules on paper but no shared information layer. The 2006 evacuation circuit, the 1990 MDO chain, the 1970 civil-status deadlines and the 2025 perinatal protocol each define who must agree with whom and which form travels. None of them defines a channel faster than a phone call or more reliable than a patient's pocket. The 2026 reforms (a transfer officer per establishment, DSP coordination, a transfer platform and a national DME) all target the same weak point: the moment a request leaves one establishment and must be accepted by another. All of them are still unverified in operation. For a hackathon team, the most useful real-world fact is that the sending doctor, the receiving doctor, the receiving director and the escort are four separate validators, and the evidence shows hand-offs between them breaking repeatedly for 28 years.

The legal picture points the same way. Statutory reporting to the SEMEP, DSP, INSP, état civil and CNPM is clearly authorised. Clinical sharing between establishments rests only on the Art. 169 team clause, patient consent and ANPDP formalities that no health system is publicly known to have completed. Anyone working in this space should treat four facts as constraints to verify on site, not as settled: patient consent, Art. 19 interconnection authorisation, per-establishment DPOs under Loi 25-11, and the absence of an access-rights decree for the DME. The single highest-value next step is fieldwork. Photograph the actual registers and forms at one CHU receiving end and one EPH sending end, and talk to the newly named transfer officers.

## Bibliography

**Primary legal and official texts**
- Loi 18-11 relative à la santé (MIPH compendium): https://www.miph.gov.dz/fr/wp-content/uploads/2025/08/receuil-fr-f.pdf
- Loi 18-11 (CNAS-hosted JO copy): https://cnas.dz/wp-content/themes/cnas/assets/pdfs/18-11.pdf
- Loi 18-07, JO n°34 reproduction: https://fhc.univ-boumerdes.dz/wp-content/uploads/2026/07/loi_18-07_fr.pdf
- Loi 25-11 digest (UpGrowth): https://www.upgrowth.dz/journal-officiel/loi-25-11-delegue-protection-donnees-personnelles
- Ordonnance 70-20, code de l'état civil: https://extranet.who.int/cpcd/sites/default/files/public_file_repository/DZA_Algeria_Ordonnance-No-70-20-portant-code-de-l-etat-civil_1970.pdf
- Loi 14-08 (premier-ministre.gov.dz): https://premier-ministre.gov.dz/fr/document/loi-n0-14-08-modifiant-et-completant-l-ordonnance-n0-70-20-relative-a-l-etat-civil
- JO 2016 n°12 (décret 16-80): https://archive.gazettes.africa/archive/dz/2016/dz-government-gazette-dated-2016-02-28-no-12.pdf
- Décret exécutif 21-136 (private establishments): https://www.upgrowth.dz/reference/decret-executif-n-21-136-du-7-avril-2021-fixant-les-conditions-et-les-modalites
- Instruction 007/MSPRH/MIN 2006 and Instruction 03/1998, reproduced in the Tlemcen thesis: https://dspace.univ-tlemcen.dz/server/api/core/bitstreams/c16897a3-4745-42d5-b458-08dc0c402e14/content
- MoH perinatal protocol, 2025 edition (UNICEF): https://www.unicef.org/algeria/media/2481/file/Protocole%20et%20Procedures%20de%20prise%20en%20charge%20de%20la%20grossesse,%20de%20l'accouchement%20et%20de%20la%20p%C3%A9riode%20post%20natale.pdf.pdf
- National carnet de santé, 2014: https://www.technet-21.org/media/com_resources/hbr/7556/DZA-CC_61-01-HOME-BASED-RECORD-2014-fra-1083214324-carnet_de_sant_Algrie_2014.pdf
- UNICEF Algeria, carnet de santé page: https://www.unicef.org/algeria/documents/le-carnet-de-sant%C3%A9
- ORSEC decree 85-231 (FAOLEX): https://faolex.fao.org/docs/pdf/alg78794.pdf
- Interior Ministry, ID4Africa 2026 slides: https://id4africa.com/2026/files/T2-3-S3-4-Algeria-FINAL.pdf

**Academic and institutional**
- Ait-Mohand, MDO surveillance, JAM 2020: https://asjp.cerist.dz/en/downArticle/506/28/2/232572
- SEMEP CHU Constantine, Bulletin MDO 2024: https://univ-constantine3.dz/wp-content/uploads/2025/08/Bulletin-MDO-2024-SEMEP_CHU-Constantine_030825.pdf
- Constantine 3, MDO surveillance course 2025: https://facmed.univ-constantine3.dz/wp-content/uploads/2025/11/5AMD-Surveillance-MDO.pdf
- Annaba forensic course (déontologie Arts 36–41, CP 301): https://docs.google.com/document/d/1kWRL5okcV5LRbOBtEd6ErCSONmfogk-m/export?format=pdf
- Sétif déontologie course: https://csricted.univ-setif.dz/2/ProgrammeCours/11.05.DEONTOLOGIE%20MEDICALE%20(II)%20(1).pdf
- Sétif pharmacovigilance course: https://csricted.univ-setif.dz/2/ProgrammeCours/18.03.pharmacovigilance.pdf
- UMMTO BE mémoire (CHU Tizi-Ouzou): https://dspace.ummto.dz/server/api/core/bitstreams/4e768af0-bc1d-4a15-8c57-741f2d63e9ad/content
- UMMTO médecin traitant thesis 2018: https://dspace.ummto.dz/server/api/core/bitstreams/609f992e-30bf-4476-858c-16097564219d/content
- Insaniyat, Chougrani 1998 (CNAS–hospital information): https://www.insaniyat.crasc.dz/en/article/la-contractualisation-et-linformation-defis-et-enjeux-entre-les-financeurs-et-les-producteurs-de-soins-en-algerie
- WHO AFRO, IPA COVID-19 lab: https://afro.who.int/news/algerias-main-lab-anchors-covid-19-response
- Pasteur Network, IPA page: https://pasteur-network.org/who-we-are/our-network/institute/institut-pasteur-dalgerie
- EM-Consulte, Hémovigilance: https://www.em-consulte.com/article/932921/resume/hemovigilance
- ANG état des lieux 2019: https://www.agence-biomedecine.fr/IMG/pdf/etat_des_lieux_2019_du_prl_et_de_la_greffe_-_algerie.pdf
- Univ. Tlemcen course on organ articles: https://elearn.univ-tlemcen.dz/mod/resource/view.php?id=47446
- UNFPA Algeria, maternal-death notification: https://algeria.unfpa.org/en/node/45763
- CLEISS, 2019 Franco-Algerian protocol: https://www.cleiss.fr/actu/2019/1902-acces-soins-algeriens.html

**Press: transfers, emergencies, perinatal**
- Algérie360, 27 Oct 2026 note: https://www.algerie360.com/transfert-patients-wilayas-ministere-sante/
- Awras, 27 Oct 2026 note: https://www.awras.com/%d9%88%d8%b2%d8%a7%d8%b1%d8%a9-%d8%a7%d9%84%d8%b5%d8%ad%d8%a9-%d8%aa%d8%b4%d8%af%d8%af-%d8%b4%d8%b1%d9%88%d8%b7-%d8%aa%d8%ad%d9%88%d9%8a%d9%84-%d8%a7%d9%84%d9%85%d8%b1%d8%b6%d9%89-%d9%88%d8%aa%d9%84/
- Algérie-Eco/APS, Dec 2025 transfer statement: https://algerie-eco.com/?p=232269
- Osiris, transfer platform Dec 2025: https://www.osiris.sn/algerie-le-ministere-de-la-sante-lance-la-numerisation-du-processus-de.html
- Akhbar Elsabah, July 2025 urgences decision: https://akhbarelsabahonline.dz/%D9%87%D9%8A%D9%83%D9%84%D8%A9-%D8%AC%D8%AF%D9%8A%D8%AF%D8%A9-%D9%84%D9%84%D8%A7%D8%B3%D8%AA%D8%B9%D8%AC%D8%A7%D9%84%D8%A7%D8%AA-%D8%A7%D9%84%D8%B7%D8%A8%D9%8A%D8%A9-%D9%81%D8%B1%D8%B2-%D8%A7%D9%84/
- Ennahar 2017, out-of-wilaya transfers: https://www.ennaharonline.com/نقل-المرضى-إلى-مستشفيات-خارج-مقر-سكناه/
- Ennahar 2020, transfers: https://www.ennaharonline.com/مكان-للولادة-وسرير-في-الإنعاش-تمرمد/
- Awras 2021, Benbouzid on bed refusals: https://www.awras.com/%d9%88%d8%b2%d9%8a%d8%b1-%d8%a7%d9%84%d8%b5%d8%ad%d8%a9-%d9%8a%d8%b1%d9%81%d8%b6-%d8%aa%d8%ad%d9%88%d9%8a%d9%84-%d8%a7%d9%84%d9%85%d8%b1%d8%b6%d9%89-%d8%a8%d9%8a%d9%86-%d8%a7%d9%84%d9%85%d8%b3%d8%aa/
- Echorouk 2006, Bouira ambulance: https://www.echoroukonline.com/%d9%88%d9%81%d8%a7%d8%a9-%d9%85%d8%b1%d9%8a%d8%b6-%d9%81%d9%8a-%d8%ad%d8%a7%d9%84%d8%a9-%d9%85%d8%b3%d8%aa%d8%b9%d8%ac%d9%84%d8%a9-%d8%a8%d8%b9%d8%af-16-%d8%b3%d8%a7%d8%b9%d8%a9-%d9%85%d9%86-%d8%a7/amp
- Algérie360 2010, Oran urgences: https://www.algerie360.com/la-sante-toujours-malade-humanisation-des-urgences-une-chimere/
- El Watan 2021, SAMU Alger: https://www.elwatan.com/regions/centre/alger/samu-dalger-reprise-de-lactivite-habituelle-suite-a-la-baisse-des-cas-de-coronavirus-15-04-2021
- L'Expression, Constantine regulation centre: https://www.lexpressiondz.com/info-en-continu/constantine-un-centre-de-regulation-pour-optimiser-la-prise-en-charge-des-urgences-medico-chirurgicales-352812
- Wikipedia FR, Protection civile en Algérie: https://fr.wikipedia.org/wiki/Protection_civile_en_Alg%C3%A9rie
- APS, Boumerdès evacuation 2026: https://www.aps.dz/fr/algerie/actualite-nationale/ms8z28s1-evacuation-des-blesses-vers-les-hopitaux-de-boumerdes-thenia-et-salim-zemirli-a-el-harrach
- Dzair-Tube, Boumerdès 2026: https://www.dzair-tube.dz/en/boumerdes-bus-tragedy-hospitals-maintain-full-emergency-mobilisation-as-most-survivors-stabilise/
- Liberté, Kabylie fires 2021: https://www.liberte-algerie.com/actualite/enterre-ses-morts-363293
- Liberté, transfer abroad 2021: https://www.liberte-algerie.com/actualite/a-quand-leur-transfert-a-l-etranger-365421
- APS, Chaulet burns 2021: https://www.aps.dz/sante-science-technologie/126275-incendies-benbouzid-au-chevet-des-enfants-brules-a-la-clinique-pierre-et-claudine-chaulet-a-alger
- Algérie360/APS, Algiers réseau femme gestante 2018: https://www.algerie360.com/reseau-de-femme-gestante-enceinte-de-wilaya-dalger-operationnel-a-partir-de-jeudi/
- Algérie360, Djelfa inquiry 2017: https://www.algerie360.com/conclusion-de-lenquete-sur-le-deces-de-la-parturiente-a-djelfa-le-mari-na-pas-refuse-que-sa-femme-soit-examinee-par-un-medecin-homme/
- L'Expression, Djelfa 2017: http://www.lexpressiondz.com/actualite/272854-l-affaire-se-complique.html
- Algérie360, Constantine maternity 90%: https://www.algerie360.com/maternite-de-constantine-pres-de-90-des-parturientes-proviennent-des-wilayas-voisines/
- Algérie360, jumelage 2014: https://www.algerie360.com/la-sante-au-niveau-des-wilayas-du-sud-le-jumelage-a-la-rescousse/
- Algérie360, Tizi-Ouzou–Tamanrasset jumelage: https://www.algerie360.com/sante-jumelage-entre-le-chu-de-tizi-ouzou-et-lhopital-de-tamanrasset-922-consultations-effectuees/
- Algérie360, RT-DZ 2016: https://www.algerie360.com/le-reseau-de-telemedecine-rt-dz-officiellement-lance-en-algerie/
- Radio Algérie, April 2026 telemedicine platform: https://news.radioalgerie.dz/fr/node/83547

**Press: clinical support, private sector, CNAS**
- Le360, PCR delays 2020: https://afrique.le360.ma/algerie/politique/2020/07/23/31244-algerie-covid-19-plus-de-tests-pcr-disponibles-une-attente-de-15-jours-pour-les-resultats-31244/
- TSA, Algiers CTS: https://www.tsa-algerie.com/penuries-rarete-des-donneurs-manque-de-materiel-dans-les-coulisses-des-centres-de-transfusion-sanguine-dalger/
- AllAfrica, ANG June 2026: https://fr.allafrica.com/stories/202606150204.html
- Algérie-Eco, PCH e-orders 2023: https://algerie-eco.com/2023/11/11/numerisation-de-la-pch-plus-de-80000-bons-de-commandes-electroniques-honores/
- AllAfrica, PCH stock visibility 2025: https://fr.allafrica.com/stories/202508150073.html
- Algérie360, 2009 shortages: https://www.algerie360.com/penurie-de-medicaments-dans-les-hopitaux/
- Algérie360, Tizi Ouzou scanners: https://www.algerie360.com/tizi-ouzou-des-scanners-sommeillent-dans-les-hopitaux/
- Algérie360, Constantine MRI: https://www.algerie360.com/constantine-lirm-encore-en-panne-le-chu-aussi/
- Awras, wasta for MRI: https://www.awras.com/%d9%86%d8%a7%d8%a6%d8%a8-%d8%a8%d8%b1%d9%84%d9%85%d8%a7%d9%86%d9%8a-%d9%8a%d8%ab%d9%8a%d8%b1-%d9%82%d8%b6%d9%8a%d8%a9-%d8%a7%d9%84%d9%88%d8%b3%d8%a7%d8%b7%d8%a9-%d9%81%d9%8a-%d8%a7%d9%84%d9%85%d8%b3/
- Echorouk 2009, clinic complication: https://www.echoroukonline.com/%d9%88%d9%81%d8%a7%d8%a9-%d8%a7%d9%85%d8%b1%d8%a3%d8%a9-%d8%a8%d8%b9%d8%af-%d8%a3%d9%86-%d9%87%d8%b1%d9%91%d8%a8%d9%87%d8%a7-%d8%ac%d8%b1%d8%a7%d8%ad-%d9%86%d8%ad%d9%88-%d8%b9%d9%8a%d8%a7%d8%af/amp
- Echorouk 2008, clinic inspections: https://www.echoroukonline.com/أوامر-بالغلق-النهائي-للعيادات-الخاصة
- Algérie-Eco, décret 26-202: https://algerie-eco.com/2026/05/31/cumul-dactivites-de-nouvelles-regles-pour-les-medecins-enseignants-et-chercheurs/
- Algérie-Eco, CNAS–clinics avenant 2025: https://algerie-eco.com/2025/03/01/convention-cnas-cliniques-privees-les-actes-de-chirurgie-cerebro-vasculaire-desormais-couverts/
- ObservAlgérie, TSE restriction 2025: https://observalgerie.com/2025/02/23/societe/algerie-baisse-transferts-patients-a-letranger-soins/
- AllAfrica, CHU Mustapha penitentiary dialysis: https://fr.allafrica.com/stories/202507010546.html
- Ennahar, mixed hospitals: https://www.ennaharonline.com/بوتفليقة-يقر-استحداث-مستشفيات-مختلطة/
- Algérie360, death certificate 2017: https://www.algerie360.com/tlemcen-du-nouveau-pour-le-certificat-de-deces/
- Radio Algérie, cancer registry: https://news.radioalgerie.dz/fr/node/73122

**Press: digital infrastructure and data protection**
- Radio Algérie, DG Information Systems, 14 Jul 2026: https://news.radioalgerie.dz/ar/node/90382
- Elwassat, circular 99 (Jul 2026): https://elwassat.dz/211267-2/
- Ouest Tribune, 15 Nov 2026 deadline: https://ouest-tribune.dz/activation-du-systeme-de-dossier-medical-electronique-dans-les-hopitaux-le-15-novembre-fixe-comme-date-butoir/
- IT Mag, 13 Oct 2026: https://www.itmag.dz/2026/10/13/hopital-numerique-br-le-coup-de-grace-au-dossier-papier/
- APS, fibre push 22 Oct 2026: https://www.aps.dz/fr/algerie/sante-et-environnement/mvjs9dgl-le-ministre-de-la-sante-souligne-la-necessite-de-parachever-le-raccordement-des-services-hospitaliers-a-la-fibre-optique-avant-le-15-novembre
- Horizons, CHU Mustapha digital 2025: https://www.horizons.dz/2025/10/horizons-dz-societe-le-chu-mustapha-pacha-a-lere-numerique/
- Algérie360, digital-health agency dissolved: https://www.algerie360.com/dissolution-de-lagence-nationale-de-la-numerisation-en-sante-le-ministre-officialise-la-decision/
- Osiris/APS, ANPDP portal: https://www.osiris.sn/Algerie-Lancement-du-portail.html
- AllAfrica, ANPDP interconnection call 2025: https://fr.allafrica.com/stories/202501290119.html
