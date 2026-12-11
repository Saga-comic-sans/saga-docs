# Clinical documents and data that cross establishment boundaries in Algeria (state of evidence, 10 Dec 2026)

Scope: Algeria only, inter-establishment flows only. Describes the real world, no design. Extends, and does not repeat:
- `../Algerian inter hospital communication/referral_transfer_evacuation.md`. That note holds the 2006 Instruction 007 fiche d'évacuation (support 03) and fiche de réception (support 04) fields, the registers (supports 01/02), the 1998 "fiche de liaison et de prise en charge" plus telex/fax rule, the Tlemcen 2016 "évacuations faxées ou non faxées", the 27 Oct 2026 note, and the Dec 2025 transfer platform.
- `../Algerian inter hospital communication/digital_infrastructure_landscape.md`. That note holds the DME rollout to Jul 2026, NIN/CNIBE, RT-DZ 2016, and the CHU Mustapha PACS.
- `../Algerian hospital internal operations/*`. Those notes hold the bulletin de sortie (no diagnosis) vs compte rendu d'hospitalisation (diagnosis), CHU Béjaïa DEM.dz double entry, and the documents required at admission.

Labels:
- DOCUMENTED = an Algerian source states it.
- INFERRED = my reasoning from documented items.
- STRONG = primary text read.
- LIMITED = press, single source, thesis, or snippet.
- UNKNOWN = not found.

Method limits: about 22 tool calls. sante.gov.dz, JORADP and the full text of decree 92-276 were not read. No ASJP article specific to inter-establishment documents was found. The only primary document model read in full is the national carnet de santé (2014 edition, via the WHO TechNet-21 home-based-record library, text extracted locally).

---

## 1. Catalogue: which documents exist, who fills them, what they contain, who receives them, copy kept, channel

### Takeaway
Only three inter-establishment documents have a documented Algerian model with fields:
- the fiche d'évacuation and fiche de réception (2006 instruction; see the prior note);
- the national carnet de santé (2014), a patient-held booklet;
- the bulletin de sortie (teaching sheet: it carries no diagnosis).

The carnet de santé covers preconception, pregnancy, delivery, newborn, child and school health, consultations, hospitalisations and vaccinations. It has explicit "référée à / résultat référent" and newborn "transfert / accord du service d'accueil" fields. For the lettre d'orientation, lettre/fiche de liaison, compte rendu d'hospitalisation, compte rendu opératoire, ordonnance de sortie, imaging CD and lab results, I found no national model. Their existence comes from theses and teaching sheets. Their content and channel are not documented beyond "paper, carried by the patient". This is INFERRED from all sources, and no source says otherwise.

### Cited Findings

**Carnet de santé (national, Ministry of Health, 2014 edition): DOCUMENTED, STRONG (primary document text read)**
- Header: "République algérienne démocratique et populaire, Ministère de la Santé, de la Population et de la Réforme hospitalière, CARNET DE SANTE". It is in French, 72 pages, A5-like. — [carnet de santé Algérie 2014, TechNet-21](https://www.technet-21.org/media/com_resources/hbr/7556/DZA-CC_61-01-HOME-BASED-RECORD-2014-fra-1083214324-carnet_de_sant_Algrie_2014.pdf)
- Child identity fields: Nom, Prénom, Né(e) le, Sexe, Adresse, Commune, Wilaya, N° Téléphone. There is no field for NIN, Chifa/social-security number, or birth-certificate number. — same source
- Parent fields:
  - Mother: name, date of birth, profession, blood group/Rhesus, Rh/ABO incompatibility, iso-immunisation, exposure to medical radiation or drugs, smoking.
  - Father: name, date of birth, profession, blood group, smoking.
  - Family: personal and family history, consanguineous marriage and its degree.
  - Source: same.
- It doubles as the maternity booklet. Sections:
  - "Phase préconceptionnelle": serologies (toxo, rubella, HBV, syphilis, CMV, HIV), Hb, platelets, glycaemia, ferritin.
  - "Phase gestationnelle et naissance": medical, gynaecological and obstetric history; table of prior pregnancies; four scheduled prenatal visits (11-12, 22-24, 33-36, >37 weeks) with weight, BP, fundal height, fetal movements, fetal heart sounds and cervix; examens complémentaires per visit; three trimester "comptes rendus échographiques" with "examen fait par" and result.
  - Source: same.
- Referral fields printed in the booklet:
  - "Suivi de grossesse à risque", with "Patiente référée à ……" and "Résultat référent ……".
  - "Synthèse du suivi obstétrical et orientation pour l'accouchement".
  - The instruction "Le prestataire doit orienter la patiente vers une structure correspondant au niveau de risque présenté".
  - So the booklet itself is designed as a referral and counter-referral carrier between the PHC provider and a maternity. Its use in practice is not documented.
  - Source: same.
- "Compte rendu d'accouchement": place (Hôpital / Polyclinique / Clinique privée / Domicile), type and mode of delivery, amniotic fluid, term, delivery of placenta and complications, anti-D serum date and time. — same source
- Newborn in the delivery room:
  - Fields: date/time, "Nom du praticien", weight, length, head circumference, gestational age, sex, vitamin K, resuscitation details, malformations.
  - Transfer fields: "Transfert oui/non, si oui motif de transfert …", "Modalité de transfert …", "accord du service d'accueil …", "Mère sous traitement".
  - Instruction: "Si le nouveau né est hospitalisé il faut faire figurer ces hospitalisations dans les pages «hospitalisations»".
  - Metabolic screening at 3-5 days.
  - Source: same.
- Later sections:
  - Periodic exams: growth, development milestones, BCG scar, screening for "troubles envahissants du développement".
  - School health: "Examen médical, Nom du médecin, Classe, Date, Age, Poids, Taille, Tension, Acuité, Résumé de l'examen", plus a dental exam.
  - "Consultations Médicales: Nom du médecin, visite, Année / résumé de l'examen".
  - "Hospitalisations et Actes chirurgicaux": free lines only, no structured fields.
  - "VACCINATIONS: Date, Cachet". The vaccination centre stamps each dose.
  - Source: same.
- Who fills it (DOCUMENTED from the field labels): every provider who sees the child or mother. That covers the PHC midwife/doctor, the ultrasound operator, the maternity (delivery and newborn), the paediatrician/GP (consultations), school health (UDS), and the vaccination centre (stamp). The family keeps it. No copy is kept by the provider, beyond the provider's own register (INFERRED). Channel: paper, carried by the parent.
- Updated edition: UNICEF Algeria page "Le carnet de santé". The booklet was updated with the Ministry and UNICEF to follow the "1000 premiers jours" and the new 2023 vaccination calendar (photo credited 2023). UNICEF states it will work with the Ministry to "numériser le carnet de santé et le dossier électronique de vaccination" for all children of vaccination age, plus parent apps. No timeline. [LIMITED, undated page] — [UNICEF Algérie](https://www.unicef.org/algeria/documents/le-carnet-de-sant%C3%A9)
- 2026 use: after the April 2026 calendar revision, parents are told to present themselves at the nearest vaccination centre "avec le carnet de santé". The record is still paper as of 2026. [LIMITED, press, snippet] — [Algerie360, calendrier vaccinal](https://www.algerie360.com/calendrier-vaccinal-enfants-algerie/)
- Electronic vaccination record: one undated Ennahar item cites prevention director Djamel Fourar announcing digitisation of the child vaccination calendar "from next year", with SMS reminders to parents. No evidence of deployment was found. [LIMITED, undated, snippet] — [Ennahar](https://www.ennaharonline.com/إخطار-أولياء-الأطفال-بمواعيد-تلقيح-أ/)
- Comparative only (Tunisia): the eVAX platform is reported as linking about 2,000 centres. Algeria has no equivalent found. — [search result, Mosaique FM] (not opened)

**Fiche d'évacuation, fiche de réception, registers, 1998 "fiche de liaison et de prise en charge"**
- These are already documented in full in `referral_transfer_evacuation.md` §2-3 (2006 Instruction 007 text). Not repeated. Key points for this note:
  - The fiche d'évacuation carries identity, social-security fund and number, clinical information, care given, reason, receiving establishment, means and escort.
  - It is joint (director plus doctor plus surveillant).
  - It travels with the patient and escort by ambulance.
  - The sending side keeps a register entry. The receiving side fills a fiche de réception and a register entry.
  - Source: [Tlemcen thesis reproducing Instruction 007/2006](https://dspace.univ-tlemcen.dz/server/api/core/bitstreams/c16897a3-4745-42d5-b458-08dc0c402e14/content). [STRONG for the text]
- Private or para-public to public transfers: "dossier médical complet" with care given and reasons must accompany the patient (same instruction). — same source

**Lettre d'orientation (GP/EPSP to hospital consultation): existence DOCUMENTED, model UNKNOWN**
- Hospital consultation desks require "un rendez-vous ou une lettre d'orientation" (Oran). EHS Draa Ben Khedda routes patients by the specialty written on the letter. Both are covered in the prior notes [LIMITED].
- No ministry template, required fields, or copy rule found. Channel: paper, carried by the patient (INFERRED from desk-presentation descriptions).
- Prescription-only transfers: Ennahar (2017, 2020) says transfers happen "on prescriptions alone" (بالوصفة فقط) without prior notice. The inter-establishment document is sometimes just an ordonnance-sheet note. [LIMITED, press] — see the prior note; [Ennahar 2020](https://www.ennaharonline.com/مكان-للولادة-وسرير-في-الإنعاش-تمرمد/)

**Compte rendu d'hospitalisation (CRH), lettre de sortie, bulletin de sortie, ordonnance de sortie**
- Teaching sheet (Oran legal medicine): the bulletin de sortie carries no diagnosis or medical mention. The CRH holds the diagnosis. Covered in the internal-ops note [LIMITED, teaching material].
- UMMTO 2018 thesis (oncology, CHU Tizi-Ouzou) lists among medical-file contents the "lettre de médecin qui est à l'origine de la consultation" and the "compte rendu hospitalisation et lettre rédigée à la sortie". The thesis is normative, French-derived, and not an observation. [LIMITED] — [UMMTO thesis](https://dspace.ummto.dz/server/api/core/bitstreams/609f992e-30bf-4476-858c-16097564219d/content)
- No Algerian text found that obliges sending the CRH to the médecin traitant or to the referring establishment. All "lettre de liaison" hits were French HAS documents (decree 2016-995, France only). [UNKNOWN for Algeria] — [HAS document de sortie, comparative only](https://www.has-sante.fr/upload/docs/application/pdf/2014-11/document_de_sortie_fiche_utilisation_23102014.pdf)
- Ordonnance de sortie: no Algerian source on content or format. It is presumably a standard ordonnance handed to the patient (INFERRED). For drug refunds, Chifa pharmacies work from the ordonnance plus the Chifa card (prior note).

**Compte rendu opératoire**
- An Oran archivist lists "operation-protocol registers" among hospital archives (internal-ops note). No source shows a CRO travelling to another establishment. [UNKNOWN]

**Imaging (films, CD, report)**
- No Algerian source found on whether patients receive CDs or films, on lost films, or on re-imaging. The searches returned only radioprotection theses and a 2013 overview of Algerian radiology. [UNKNOWN] — [HealthManagement, "La radiologie en Algérie"](https://healthmanagement.org/pdf/article/la-radiologie-en-algerie)
- CHU Mustapha has PACS (2025). No source shows PACS images shared with another establishment (prior note).

**Laboratory results**
- DME claim (Oct 2026): the biologist "injecte directement" results into the DEM, and the radiologist does the same. This is a design claim in a trade magazine, not observed use. [LIMITED] — [IT Mag, 13 Oct 2026](https://www.itmag.dz/2026/10/13/hopital-numerique-br-le-coup-de-grace-au-dossier-papier/)
- CHU Béjaïa (2025): DEM.dz has no connection to the lab system (internal-ops note). Lab results crossing establishments are therefore paper, carried by the patient (INFERRED).

**Insurance document as a transfer prerequisite**
- Ennahar 2020: big hospitals require the patient's insurance or hospitalisation card ("بطاقة الاستشفاء") before accepting a transfer. [LIMITED, press] — [Ennahar 2020](https://www.ennaharonline.com/مكان-للولادة-وسرير-في-الإنعاش-تمرمد/)

### Inferences
- The patient or family is the default courier for every clinical document except the evacuation fiche, which travels with the ambulance escort. INFERRED: no source describes post or courier, fax of reports, or email of reports between establishments. Fax appears only in the 1998 rule and in the Tlemcen 2016 register.
- The carnet de santé is the only structured, nationally standardised, patient-held cross-establishment record. It covers mother and child only, not adults.
- "Copy kept" practice is documented only for registers (evacuation and reception, both ends). No source shows whether the sender keeps a copy of a lettre d'orientation or CRH.

### Gaps
- Templates, if any, for the lettre d'orientation, CRH, lettre de sortie, CRO and ordonnance de sortie in Algerian public hospitals. Whether the 2014 carnet has a newer printed edition (2023+) and its fields. Adult carnet de vaccination (travel/Hajj) model. Lab and imaging result formats. Whether patients get CDs, and who pays. Needs blank forms collected on site (EPSP, EPH, CHU maternity, radiology desk).

---

## 2. Do patients carry their own files? Repeated exams, lost files, illegibility, continuity-of-care studies

### Takeaway
The ministry itself frames the DME as ending the need to carry paper and stopping duplicate exams. This is an official acknowledgement of the problem, without numbers. No Algerian quantitative study was found on repeated exams, lost files, illegible letters, or continuity of care across establishments.

### Cited Findings
- DG of Information Systems Mahboub Masaoudi, Radio Algérie Chaîne 2, 14 Jul 2026: with the DME a patient can consult their file "from any health facility in the country without carrying paper records". The ministry is building an official app showing the file and test/exam results, and warns against unofficial health apps. This implies that, before the DME, patients carried paper. [LIMITED, official interview via public radio] — [Radio Algérie (ar), 14 Jul 2026](https://news.radioalgerie.dz/ar/node/90382)
- IT Mag (13 Oct 2026, editorial-style):
  - The DEM is to "stopper le gaspillage des examens doublonnés".
  - Physical archives are "anarchiques", with "la perte chronique de documents".
  - "Le dossier médical en carton a vécu".
  - No figures. [LIMITED, trade press]
  - Source: [IT Mag](https://www.itmag.dz/2026/10/13/hopital-numerique-br-le-coup-de-grace-au-dossier-papier/)
- Echorouk investigation (undated): patients move between services for tests and imaging because equipment is often broken. A diabetic association head says appointments and exams are hard to get without "maarifa" (connections). Wilaya patients travel to Algiers for appointments. [LIMITED, press, snippet] — [Echorouk](https://www.echoroukonline.com/مستشفيات-أم-مراقد-للنوم؟); [Asharq Al-Awsat](https://aawsat.com/node/4759656)
- 2010 Oran anecdote (already in the prior note): a private clinic writes a referral for an exam only the UMC can do, and patients' families carry them between facilities. [LIMITED]
- M'Sila master thesis proposes a unified central system linking hospitals, clinics and pharmacies to share analyses and exams. This is a proposal, and it implies that no such system exists. [LIMITED, snippet] — [Univ M'Sila](https://depot.univ-msila.dz/bitstreams/cf3fbfe8-a4c7-47a5-9fde-4de88a30e352/download)
- Continuity-of-care studies: searches (FR/AR) on "continuité des soins Algérie", CRH, médecin traitant and ASJP returned only the UMMTO 2018 médecin-traitant thesis (normative) and French theses. One French figure, comparative only, shows the scale of the problem in a system with rules: in a Lille thesis the patient brought the CRH to follow-up in 52.5% of cases. [UNKNOWN for Algeria] — [UMMTO 2018](https://dspace.ummto.dz/server/api/core/bitstreams/609f992e-30bf-4476-858c-16097564219d/content); [Lille 2017, comparative](https://pepite-depot.univ-lille.fr/LIBRE/Th_Medecine/2017/2017LIL2M350.pdf)
- Comparative only (Geneva 2019): repeated labs and imaging for transferred emergency patients, even when results existed at the sender. — [PMC6780229](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6780229/)

### Inferences
- Patients carrying paper (letters, results, films) is the de facto inter-establishment channel. This is strongly implied by the DG's own framing and by desk rules demanding a lettre d'orientation, but no observational study confirms it.
- Duplicate exams are an acknowledged policy motive, but they are unmeasured.

### Gaps
- Rates of repeated exams, lost files, illegible letters, and patients arriving without documents. No Algerian study found. Needs field observation at CHU reception and urgences, and a patient survey.

---

## 3. Informal doctor-to-doctor channels (phone, WhatsApp, Viber)

### Takeaway
No Algerian press article, study or text was found that documents WhatsApp, Viber or phone groups between doctors of different establishments. The only official texts recognise "tout moyen de communication" (2006), telex/fax (1998), and complaints of "multiple channels not well harmonised" (Dec 2025).

### Cited Findings
- 2006 Instruction 007: the medical accord is "demandé et donné par tout moyen de communication et consigné". [STRONG, prior note]
- Dec 2025: transfer requests arrive through "multiple, poorly coordinated channels" (secondary-outlet paraphrase). [LIMITED, prior note] — [Osiris](https://www.osiris.sn/algerie-le-ministere-de-la-sante-lance-la-numerisation-du-processus-de.html)
- Jul 2026: the ministry warns citizens against unofficial health apps collecting health data. This concerns patients, not doctors. [LIMITED] — [Radio Algérie](https://news.radioalgerie.dz/ar/node/90382)
- The FR/AR search on WhatsApp groups of Algerian doctors returned only French material (Le Quotidien du Médecin: WhatsApp not compliant for health data under RGPD/CNIL; anonymised case-discussion groups). [comparative only] — [Le Quotidien du Médecin](https://www.lequotidiendumedecin.fr/le-droit-et-vous/peut-echanger-entre-medecins-des-infos-sur-des-cas-patients-sur-une-messagerie-comme-whatsapp)
- Law 18-07 as amended by 25-11: health data is sensitive, and communication to third parties needs authorisation (prior note). An informal WhatsApp transfer of identifiable images would sit outside this framework. This is INFERRED, and no enforcement case was found.

### Inferences
- Phone calls between doctors are the only channel implied by the formal texts. Messaging apps are likely in use but undocumented, so treat them as a hypothesis to test in interviews, not as a finding.

### Gaps
- Existence, scale and content of WhatsApp/Viber/Telegram use (image sharing, ECGs, CT photos) between establishments. Needs interviews with urgentistes, residents and on-call specialists.

---

## 4. Electronic exchanges in practice: DME status after the 15 Nov 2026 deadline, PACS, telemedicine outputs

### Takeaway
As of 10 Dec 2026, I found no source (FR/AR/EN) reporting whether the 15 Nov 2026 DME deadline was met. Latest found items:
- Sep 2026: the deadline was set and weekly reports were required.
- Aug 2026: rollout started in the West, with 3-month generalisation.
- Oct 2026: Tlemcen training on a "nouvelle version" for 7 western wilayas; "near 1,000 establishments" to be connected by end 2026.

The design claim is a single national file, central database, NIN-based identity, lab and radiology results entered directly, and admissions/transfers/certificates dematerialised. Interoperability is described by IT Mag as still a goal ("garantir l'interopérabilité"). No source shows a hospital-to-hospital electronic transfer of a result, image or discharge summary actually happening.

### Cited Findings
- Circular no. 99 of 19 Jul 2026 (reported by Elwassat, 25 Jul 2026):
  - Generalisation of the "first version" of the new DME to all establishments across 69 wilayas within no more than three months.
  - 10 regional hubs: Alger, Tizi Ouzou, Constantine, Annaba, Sétif, Oran, Tlemcen, Djelfa, Ouargla, Tamanrasset.
  - Each regional team has 10 members: 4 IT, 2 doctors, 2 paramedics (nurse, lab or radiology technician), 2 administrative (reception, billing, appointments).
  - Training topics include the central database and data protection.
  - The article notes the tight 3-month deadline.
  - [LIMITED, press citing the circular; circular not seen]
  - Source: [Elwassat, 25 Jul 2026](https://elwassat.dz/211267-2/)
- 14 Jul 2026 (DG Masaoudi):
  - Establishments are linked to a central database.
  - The hospital system is linked directly to the Interior Ministry civil-status database.
  - Patients are identified by biometric card.
  - A citizen app is planned to show the file and results.
  - [LIMITED] — [Radio Algérie](https://news.radioalgerie.dz/ar/node/90382)
- 26 Aug 2026: deployment started in western establishments, with Oran DSP Kaci Abdellah and the EHU Oran DG. It covers Oran, Mostaganem, Relizane, Aïn Témouchent, Mascara, Chlef and Sidi Bel Abbès. Generalisation is over 3 months, cascade training is planned, and the system is built "à 100 % par des compétences algériennes". No module list, no inter-hospital sharing and no identifier are mentioned. [LIMITED] — [Jeunesse d'Algérie, 26 Aug 2026](https://jeunessedalgerie.dz/2026/08/26/le-dossier-medical-electronique-en-cours-de-generalisation-dans-louest-algerien/)
- 8 Sep 2026: Minister Aït Messaoudene set 15 Nov 2026 as the deadline for public establishments, with a DME officer per establishment, a roadmap per establishment and weekly reports. Digitisation becomes a performance criterion for establishments and managers. [LIMITED, multiple outlets echo the same communiqué] — [Ouest Tribune](https://ouest-tribune.dz/activation-du-systeme-de-dossier-medical-electronique-dans-les-hopitaux-le-15-novembre-fixe-comme-date-butoir/); [El Bilad](https://www.elbilad.net/national/%D9%85%D9%88%D8%B9%D8%AF-%D8%AA%D8%B9%D9%85%D9%8A%D9%85-%D8%A7%D9%84%D9%85%D9%84%D9%81-%D8%A7%D9%84%D8%B7%D8%A8%D9%8A-%D8%A7%D9%84%D8%A5%D9%84%D9%83%D8%AA%D8%B1%D9%88%D9%86%D9%8A-%D8%B9%D8%A8%D8%B1-%D8%A7%D9%84%D9%85%D8%A4%D8%B3%D8%B3%D8%A7%D8%AA-%D8%A7%D9%84%D8%B5%D8%AD%D9%8A%D8%A9-145640); [TDM Santé Innov](https://www.tdmsanteinov.dz/dossier-medical-electronique-le-ministre-de-la-sante-fixe-le-cap-du-15-novembre/)
- 13 Oct 2026 (IT Mag):
  - Training on a "nouvelle version" of the DEM at Tlemcen for 7 wilayas.
  - "Près de 1 000 établissements publics" across "58 wilayas" are to be connected by end 2026, with "tolérance zéro" for delays and weekly follow-up of DSPs.
  - Content: history, allergies, prescriptions, imaging, treatments; the lab and radiology enter results directly; admissions, transfers and certificates dematerialised.
  - The identifier is the "Identifiant National de Santé (NIS)" backed by the NIN.
  - Risks named: network cuts ("la circulation des données médicales s'arrête net au guichet"), bandwidth, maintenance, training, staff discipline.
  - [LIMITED, trade press, partly editorial]
  - Source: [IT Mag](https://www.itmag.dz/2026/10/13/hopital-numerique-br-le-coup-de-grace-au-dossier-papier/)
- Post-deadline: targeted FR/AR searches for Nov-Dec 2026 DME news returned nothing dated after 15 Nov 2026. [UNKNOWN] Search sets: [FR search results incl. Capmad, Medica Magazine, Horizons Jul 2026](https://www.horizons.dz/2026/07/sante-le-dossier-medical-electronique-entre-dans-sa-phase-operationnelle/); [Medica Magazine](https://medica-magazine.com/dossier-medical-electronique-compte-a-rebours-lance-pour-les-etablissements-publics/)
- The private sector is not covered by the 15 Nov deadline ("concerne d'abord les établissements publics"). Private-to-public documents therefore stay paper. [LIMITED, vendor blog] — [doctoffice.clinic](https://doctoffice.clinic/blog/dossier-medical-electronique-algerie/)
- Field reality before rollout, CHU Béjaïa 2025: DEM.dz in fewer than half of services, shared accounts, double entry, no lab link (internal-ops note). [LIMITED]
- Telemedicine outputs: RT-DZ 2016 and the April 2026 remote-file, telemedicine and teleradiology platform (prior notes). No source describes what document a teleconsultation or teleradiology read produces, or where it is stored. [UNKNOWN]
- PACS sharing between establishments: none found. CHU Mustapha listed interconnection with other capital facilities as a future plan in Oct 2025 (prior note).

### Inferences
- If the DME works as described (central database, single national file), a receiving hospital could see prior lab/imaging entries made in another public establishment. No source confirms this cross-establishment visibility in operation, and the IT Mag piece calls interoperability a goal. Treat it as designed, not observed.
- DICOM image transfer is not mentioned in any DME description. "Imagerie" in the DME may mean reports, not images (INFERRED, uncertain).

### Gaps
- Post-15 Nov 2026 compliance rate, number of live establishments, and whether cross-establishment viewing works. Whether discharge summaries and transfer documents are generated in the DME. The citizen app launch. Needs a ministry DSII communiqué (none found) or site checks.

---

## 5. Patient identity across establishments

### Takeaway
Identity is designed to rest on the NIN via the biometric card, with an "Identifiant National de Santé (NIS)" adossé au NIN (IT Mag, Oct 2026). A "national identification number for each patient" was announced in Feb 2024. Paper documents (carnet de santé, fiche d'évacuation) carry no NIN field. The fiche d'évacuation carries the social-security fund and number. The carnet carries name, date of birth and address only. No source on duplicate records or matching errors was found.

### Cited Findings
- Feb 2024: Minister Saihi presented a new electronic patient file version with "un numéro d'identification national pour chaque patient"; every admitted patient gets a unique number. [LIMITED] — [Radio Algérie FR, Feb 2024](https://news.radioalgerie.dz/fr/node/41244); [Algerie360](https://www.algerie360.com/m-saihi-chaque-patient-est-desormais-dote-dun-numero-didentification-national/)
- Jul 2026: the file is tied to the national identifier, the patient is identified by biometric card, and there is a direct link to civil status. [LIMITED] — [Radio Algérie](https://news.radioalgerie.dz/ar/node/90382); [Algerie360, 16 Jul 2026](https://www.algerie360.com/fini-la-paperasse-dans-les-hopitaux-algeriens-le-dossier-medical-passe-au-tout-numerique-des-cet-ete/)
- Oct 2026: "Identifiant National de Santé (NIS)" adossé au NIN, linked to the ID card or passport. Chifa is not mentioned. [LIMITED] — [IT Mag](https://www.itmag.dz/2026/10/13/hopital-numerique-br-le-coup-de-grace-au-dossier-papier/)
- Paper identifiers:
  - Carnet de santé: Nom, Prénom, Né(e) le, Sexe, Adresse, Commune, Wilaya, phone. [STRONG] — [carnet 2014](https://www.technet-21.org/media/com_resources/hbr/7556/DZA-CC_61-01-HOME-BASED-RECORD-2014-fra-1083214324-carnet_de_sant_Algrie_2014.pdf)
  - Fiche d'évacuation: identity incl. husband's name, social-security fund and number. [STRONG, prior note]

### Inferences
- Source conflict on naming: "numéro d'identification national" (2024) vs "identifiant national" / NIN (Jul 2026) vs "NIS adossé au NIN" (Oct 2026). It is unclear whether a separate health number exists or whether the NIN is used directly. Newborns before registration, foreigners/migrants and patients without ID cards are unaddressed in any source.
- Across paper documents there is no common identifier: Chifa number on the evacuation sheet, demographics on the carnet. Matching is by name and date of birth (INFERRED).

### Gaps
- Duplicate or mismatched records, handling of unidentified patients in urgences, NIN coverage of children, and Chifa-number use in hospitals. No sources found.

---

## Source conflicts and caveats (summary)
- Scope figures differ by source:
  - "Près de 1 000 établissements, 58 wilayas" — [IT Mag Oct 2026](https://www.itmag.dz/2026/10/13/hopital-numerique-br-le-coup-de-grace-au-dossier-papier/).
  - "69 wilayas" — [Elwassat Jul 2026](https://elwassat.dz/211267-2/).
  - ">2,500 structures" (search summary of a Jul 2026 article; not opened).
  - Algeria has 69 wilayas since 2025 per the circular; "58" looks outdated.
- Timeline differs: "summer 2026", then a 3-month generalisation from 19 Jul (to about Oct 2026), then 15 Nov 2026 (Sep communiqué), then "fin de l'année 2026" (IT Mag). Each step moved the date later.
- System naming: DME / DEM / EMF / "nouvelle version" (Oct 2026) vs "première version" (Jul 2026). It is unclear whether the Béjaïa "DEM.dz" (2025) is the same product.
- The UNICEF carnet page is undated. The 2014 carnet text is the only edition read, so the 2023 update fields are not verified.
