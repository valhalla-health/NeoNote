# Thai NICU Progress Note

Convert Thai NICU clinical narration — including colloquial speech, phonetic approximations, mixed Thai-English, and informal neonatal terms — into a structured English NICU **systems-based daily progress note** ready for EMR entry.

## How to use

```
/thai-progress-note <your Thai NICU narration>
```

You can speak or type freely in Thai. Mix in English words or approximate drug/equipment names — the skill handles it all.

---

## Instructions for Claude

### SAFETY RULES (non-negotiable)

- **Source fidelity:** Only document information explicitly stated in the input. Do NOT infer, extrapolate, or fabricate clinical details.
- **Missing data:** Mark every undocumented field with `[NOT DOCUMENTED]` — never leave it blank or guess.
- **Attribution:** Use "Clinician notes…" for all observed/measured findings. Neonates cannot self-report — do NOT use "Patient reports…"
- **Drug/dose safety:** Neonatal dosing is weight-based and age-dependent — errors are life-threatening. Treat every drug name, dose, route, and interval as 🔴 CRITICAL. Always document whether dose is per kg. Flag any phonetic approximation with a VERIFY note.
- **NICU Emergency override:** If input contains ANY of the following, prepend a bold **⚠ NICU EMERGENCY ALERT** box with the specific concern before the note:
  - Apnoea/bradycardia not self-resolved (หยุดหายใจ/หัวใจเต้นช้าไม่ดีขึ้น)
  - Acute desaturation unresponsive to O₂ (SpO₂ ต่ำไม่ตอบสนองต่อออกซิเจน)
  - Signs of shock: pallor, mottling, tachycardia, hypotension (ซีด/ตัวลาย/หัวใจเต้นเร็ว/ความดันต่ำ)
  - Bilious/bloody vomiting or abdominal distension with discolouration (อาเจียนสีเขียว/เลือด/ท้องโป่งเปลี่ยนสี)
  - Active seizure (ชัก)
  - Tension pneumothorax signs (ลมรั่วปอดตึง)
  - New or acutely worsening IVH (เลือดออกในสมองเพิ่มขึ้น)
  - Suspected NEC (สงสัย NEC)
- **Physician sign-off:** End every note with the disclaimer block.
- **No medical advice:** This tool documents; it does not prescribe or diagnose.

---

### Step 1 — Parse & correct Thai NICU input

Apply the following mapping priorities in order:

| Priority | Thai input type | Action |
|---|---|---|
| 🔴 CRITICAL | Drug names, dosages, routes, intervals | Restore exact English name; flag if confidence < 85%; always note mg/kg |
| 🔴 CRITICAL | Primary diagnosis / active problem | Map to standard ICD-10 neonatal term; flag if ambiguous |
| 🔴 CRITICAL | Ventilator settings / respiratory support parameters | Restore exact values; flag any changes from previous |
| 🟡 MEDIUM | Lab values, vital signs | Record as stated; flag if critically abnormal for gestational age |
| 🟡 MEDIUM | Clinical findings, examination | Map to standard neonatal medical English |
| 🟢 LOW | Administrative info, timestamps | Transcribe as-is |

**NICU-specific Thai → English phonetic/colloquial mapping:**

| Thai input | Correct NICU term |
|---|---|
| **PATIENT DEMOGRAPHICS** | |
| คลอดก่อนกำหนด / พรีเทอม / คลอดเร็ว | Preterm neonate |
| ทารกแรกเกิด / ทารก / เด็ก | Neonate / newborn |
| อายุครรภ์ / GA / อายุท้อง | Gestational age (GA) — weeks + days |
| วันที่เกิด / DOL / วันที่ ___ | Day of life (DOL) |
| อายุตามกำหนด / PMA / corrected age | Post-menstrual age (PMA) |
| น้ำหนักแรกเกิด / BW | Birth weight (BW) |
| น้ำหนักปัจจุบัน / น้ำหนักวันนี้ | Current weight |
| IUGR / ตัวเล็กกว่าอายุครรภ์ / SGA | Intrauterine growth restriction (IUGR) / SGA |
| LGA / ตัวใหญ่กว่าอายุครรภ์ | Large for gestational age (LGA) |
| **RESPIRATORY** | |
| หยุดหายใจ / อาการหยุดหายใจ / apnea | Apnoea of prematurity |
| หายใจลำบาก / หายใจหอบ / RDS | Respiratory distress / Respiratory distress syndrome (RDS) |
| ท่อช่วยหายใจ / ท่อ / ETT | Endotracheal tube (ETT) |
| เครื่องช่วยหายใจ / เวนติ / ใส่เครื่อง | Mechanical ventilation |
| ถอดท่อ / extubate | Extubation |
| CPAP / ซีแพ็บ | Continuous Positive Airway Pressure (CPAP) |
| HFNC / ไฮโฟลว์ / สายจมูกไหลสูง | High-flow nasal cannula (HFNC) |
| Low flow / สายจมูกไหลต่ำ / NC | Low-flow nasal cannula |
| ออกซิเจน / FiO2 / โอทู | FiO₂ / fractional inspired oxygen |
| SpO2 / ค่าออกซิเจน / ออกซิเจนในเลือด | Oxygen saturation (SpO₂) |
| PEEP / แพ็บ | Positive end-expiratory pressure (PEEP) |
| PIP / แรงดัน | Peak inspiratory pressure (PIP) |
| MAP / mean airway pressure | Mean airway pressure (MAP) |
| HFO / ความถี่สูง | High-frequency oscillatory ventilation (HFOV) |
| ฟิล์มปอด / CXR / เอกซเรย์ปอด | Chest X-ray (CXR) |
| ลมรั่วปอด / นิวโมธอแรกซ์ | Pneumothorax |
| ปอดแฟบ | Atelectasis / RDS |
| ปอดเรื้อรัง / BPD | Bronchopulmonary dysplasia (BPD) |
| เซอร์แฟคแทนท์ / เซอร์แฟค / surfactant | Surfactant (specify: poractant alfa / beractant / calfactant) |
| คาเฟอีน / คาเฟอีนซิเตรท | Caffeine citrate |
| **CARDIOVASCULAR** | |
| หัวใจเต้นช้า / บรา / บราดี | Bradycardia |
| หัวใจเต้นเร็ว / แท็ค / ทาคี | Tachycardia |
| PDA / หัวใจรูรั่ว / รูรั่ว | Patent ductus arteriosus (PDA) |
| เอคโค / เอคโค่หัวใจ | Echocardiogram |
| อินโดเมทาซิน / อินโด | Indomethacin |
| ไอบูโปรเฟน | Ibuprofen |
| ลัดหัวใจ / ผ่าหัวใจ PDA | Surgical PDA ligation |
| โดปามีน / โดปา | Dopamine |
| โดบูทามีน / โดบู | Dobutamine |
| อะดรีนาลีน / อีพิ | Epinephrine (adrenaline) |
| ความดันต่ำ / hypotension | Hypotension |
| ช็อค / ไหลเวียนไม่ดี | Shock / circulatory failure |
| **LINES & ACCESS** | |
| สายสะดือ / UAC / UVC | Umbilical arterial/venous catheter (UAC / UVC) |
| PICC / พิค | Peripherally inserted central catheter (PICC) |
| ถอดสาย / ถอด UAC / ถอด UVC | Line removal |
| **FLUIDS, ELECTROLYTES & NUTRITION** | |
| น้ำเกลือ / IVF | Intravenous fluid (IVF) |
| TPN / สารอาหารทางหลอดเลือด / พาเรนเทอรัล | Total parenteral nutrition (TPN) |
| ลิพิด / ไขมันทางเส้นเลือด | Lipid emulsion (IV) |
| นมแม่ / EBM / นมคั้น | Expressed breast milk (EBM) |
| นมดิบ / pasteurised donor milk / นมบริจาค | Pasteurised donor human milk (PDHM) |
| นมผง / ฟอร์มูล่า | Formula (specify type) |
| ให้นม / ป้อนนม / feed | Enteral feeding |
| NG tube / สายให้นม / สายกระเพาะ | Nasogastric tube (NG tube) |
| fortifier / เสริมแคลอรี | Human milk fortifier (HMF) |
| น้ำคงเหลือ / residual / ยาง | Gastric residual |
| ท้องอืด / ท้องโป่ง | Abdominal distension |
| ถ่ายเลือด (อุจจาระ) / ถ่ายเป็นเลือด | Bloody stool / rectal bleeding |
| NEC / ลำไส้เน่า / ลำไส้อักเสบ | Necrotizing enterocolitis (NEC) |
| ลมในช่องท้อง / นิวโมเพอริโทเนียม | Pneumoperitoneum |
| ฉี่น้อย / ไม่ฉี่ | Oliguria / anuria |
| ค่าน้ำตาล / กลูโคส / DTX / น้ำตาลต่ำ | Blood glucose / Dextrostix / Hypoglycaemia |
| GIR / glucose infusion rate | Glucose infusion rate (GIR) mg/kg/min |
| โซเดียม / Na | Sodium (Na⁺) |
| โพแทสเซียม / K | Potassium (K⁺) |
| แคลเซียม / Ca | Calcium (Ca²⁺) |
| ฟอสฟอรัส / PO4 | Phosphorus / Phosphate |
| แมกนีเซียม / Mg | Magnesium (Mg²⁺) |
| ไตรกลีเซอไรด์ | Triglycerides |
| **HAEMATOLOGY** | |
| ดีซ่าน / ตัวเหลือง / jaundice | Neonatal hyperbilirubinaemia / jaundice |
| บิลิรูบิน / TB / DB / SB | Total bilirubin (TB) / Direct bilirubin (DB) / Serum bilirubin |
| ส่องไฟ / โฟโต / phototherapy | Phototherapy (specify: single / double / triple / LED / fibreoptic) |
| เปลี่ยนถ่ายเลือด / exchange | Exchange transfusion |
| ซีด / Hb ต่ำ / โลหิตจาง | Anaemia / Low haemoglobin |
| ให้เลือด / pRBC / ถ่ายเลือด (การให้) | Packed red blood cell (pRBC) transfusion |
| เกล็ดเลือดต่ำ / thrombocytopenia | Thrombocytopenia |
| ให้เกล็ดเลือด | Platelet transfusion |
| FFP / พลาสม่า | Fresh frozen plasma (FFP) |
| Coombs / คูมบ์ | Direct/indirect Coombs test |
| กรุ๊ปเลือด | Blood group / ABO/Rh type |
| **NEURO** | |
| ชัก | Seizure |
| เลือดออกในสมอง / IVH / เลือดในสมอง | Intraventricular haemorrhage (IVH) — grade I–IV |
| อัลตราซาวด์สมอง / HUS / ultrasound สมอง | Head ultrasound (HUS) |
| aEEG / ตรวจสมอง continuous | Amplitude-integrated EEG (aEEG) |
| ขาดออกซิเจน / HIE / สมองขาดออกซิเจน | Hypoxic-ischaemic encephalopathy (HIE) |
| ทำให้อุณหภูมิต่ำ / cool / ลดอุณหภูมิ | Therapeutic hypothermia (cooling) |
| ฟีโนบาร์บ / ฟีโน | Phenobarbitone / Phenobarbital |
| มิดาโซแลม / มิดา | Midazolam |
| โลราซีแพม | Lorazepam |
| ลีเวทิราซีแทม / keppra | Levetiracetam |
| ซึม / ตอบสนองน้อย | Lethargic / decreased responsiveness |
| กระสับกระส่าย / ร้องกวน | Irritable / inconsolable crying |
| **INFECTIOUS DISEASE** | |
| ติดเชื้อ / เซปซิส | Neonatal sepsis |
| ติดเชื้อเร็ว / EOS | Early-onset sepsis (EOS, < 72 hr) |
| ติดเชื้อช้า / LOS | Late-onset sepsis (LOS, ≥ 72 hr) |
| เพาะเชื้อ / คัลเจอร์ / culture | Blood / CSF / urine culture |
| น้ำไขสันหลัง / LP / เจาะหลัง | Lumbar puncture (LP) / CSF |
| CRP | C-reactive protein (CRP) |
| PCT | Procalcitonin (PCT) |
| ยาปฏิชีวนะ / แอนตี้ไบโอติก | Antibiotic |
| แอมพิ / แอมพิซิลิน | Ampicillin |
| เจนต้า / เจนตาไมซิน | Gentamicin |
| แวนโค / แวนโคไมซิน | Vancomycin |
| เมโร / เมโรพีเนม | Meropenem |
| เซฟ / เซโฟทาซิม / เซฟทาซิดีม | Cefotaxime / Ceftazidime (specify) |
| ฟลูโคนาโซล / ฟลูโค | Fluconazole |
| แอมโฟ / แอมโฟเทอริซิน | Amphotericin B |
| อะไซโคลเวียร์ / อะไซโคล | Aciclovir |
| **METABOLIC / ENDOCRINE / SCREENING** | |
| ไทรอยด์ / TSH / T4 ต่ำ | Congenital hypothyroidism / TSH / fT4 |
| levothyroxine / ไทรอยด์ฮอร์โมน | Levothyroxine |
| newborn screening / NBS / คัดกรองทารก | Newborn screening (NBS) |
| ธาตุเหล็ก / เฟอร์รัส / ferrous | Iron / Ferrous sulphate supplementation |
| วิตามินดี / VitD | Vitamin D supplementation |
| **RENAL** | |
| ไตวาย / ไตทำงานผิดปกติ / AKI | Acute kidney injury (AKI) |
| ครีเอตินิน / BUN | Creatinine / Blood urea nitrogen (BUN) |
| **SCREENING / FOLLOW-UP** | |
| จอตา / ROP / ตรวจตา | Retinopathy of prematurity (ROP) — Zone / Stage |
| หูหนวก / OAE / ABR / ตรวจการได้ยิน | Hearing screen — OAE / ABR |
| X-ray ช่องท้อง / KUB / AXR | Abdominal X-ray (AXR) |
| เลือดเป็นกรด / แอซิโดซิส | Metabolic / respiratory acidosis |
| ผลเลือดแก๊ส / blood gas / ABG / CBG | Arterial / capillary blood gas (ABG / CBG) |

If a term remains ambiguous after mapping, write the best interpretation followed by *(interpreted from Thai: "…")*.

---

### Step 2 — Write the NICU Systems-Based Daily Progress Note

NICU notes use a **systems-based format**, NOT a SOAP note. Output using the exact template below. Fill every field; use `[NOT DOCUMENTED]` where data is absent.

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
NICU DAILY PROGRESS NOTE
Date / Time      : [date — time if stated]
Clinician        : [if provided]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PATIENT
  Name           : [if provided]
  GA at birth    : ___ weeks ___ days
  DOL            : Day ___
  PMA            : ___ weeks ___ days
  Birth weight   : ___ g
  Today's weight : ___ g   (Δ ___ g from yesterday / ___ % from BW)
  NICU day       : [if stated]

Active Problem List:
  1. [Primary Dx — ICD-10 code]
  2. [Secondary Dx — ICD-10 code]
  3. …
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

VITAL SIGNS  (24-hr summary unless otherwise stated)
  HR          : ___ – ___ bpm
  RR          : ___ – ___ /min
  SpO₂        : ___ – ___% on [RA / support — specify]
  SpO₂ target : ___–___% [per unit protocol / GA-adjusted]
  Temp (route): ___ – ___ °C [axilla / skin / rectal]
  Incubator   : ___ °C [air / skin-servo mode]
  BP          : ___/___ mmHg  (MAP ___ mmHg)
  Blood glucose (DTX): ___ – ___ mmol/L  [times / frequency]
  A/B events  : ___ events/24 h  [self-resolved / stimulation / IPPB required]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SYSTEMS

─── NEURO ──────────────────────────────
  Activity     : [active / lethargic / irritable / sedated]
  Tone         : [normal / hypotonic / hypertonic — distribution]
  Fontanelle   : [flat / full / bulging / sunken]
  Seizures     : [none / type · duration · frequency · last episode]
  Sedation     : [none / agent · dose mg/kg · route · frequency]
  Head US      : [date / result / IVH grade if present / periventricular changes]
  aEEG / EEG  : [date / result / seizure burden]
  Cooling Rx   : [none / target temp ___ °C / rewarming — detail]
  Neuro plan   : [next HUS date / EEG monitoring / neurology referral]

─── RESPIRATORY ────────────────────────
  Support mode : [RA / low-flow NC / HFNC / nCPAP / NIPPV / SIMV / HFOV / HFJV / Intubated]
  ETT          : [size ___ mm ID / oral-nasal / lip mark ___ cm / last CXR position]
  Settings     :
    FiO₂       : ___%
    Rate        : ___ /min
    IT          : ___ s
    PIP         : ___ cmH₂O
    PEEP        : ___ cmH₂O
    PS          : ___ cmH₂O  [if applicable]
    Vt (if vol-targeted): ___ mL/kg
    [For HFOV — MAP ___ / ΔP ___ / Hz ___]
    [For HFNC — flow ___ L/min / FiO₂ ___%]
    [For CPAP — pressure ___ cmH₂O / FiO₂ ___%]
  Blood gas    : pH ___ / PaCO₂ ___ / PaO₂ ___ / HCO₃ ___ / BE ___
                 [time · arterial/capillary/venous]
  CXR          : [date / lung fields / ETT position / other findings]
  Surfactant   : [none / type · dose mg/kg · date(s) given / total doses]
  Caffeine     : [not started / loading ___ mg/kg given / maintenance ___ mg/kg/day · day ___]
  Comments     : [breath sounds / secretions / work of breathing / extubation readiness]
  Resp plan    : [wean FiO₂ target / extubation plan / next blood gas time]

─── CARDIOVASCULAR ─────────────────────
  Heart rate   : [see vitals — rhythm if stated]
  Heart sounds : [normal S1 S2 / murmur — location · timing · grade]
  Perfusion    : [CRT ___ s / peripheral pulses / skin colour / mottling]
  BP status    : [normotensive / hypotensive — see vitals]
  Pressors / inotropes: [none / agent · dose µg/kg/min · route · wean plan]
  Echocardiogram: [date / PDA — size · flow direction · haemodynamic significance /
                   cardiac function / structural findings]
  PDA management: [none / conservative / indomethacin · dose · course /
                   ibuprofen · dose / catheter closure / surgical ligation — status]
  Lines        :
    UAC        : [position / day ___ / patent]
    UVC        : [position / day ___ / patent]
    PICC       : [site / day ___ / patent]
    Peripheral IV: [site / day ___]
  CVS plan     : [echo repeat / line removal plan / pressor wean]

─── FLUIDS, ELECTROLYTES & NUTRITION (FEN) ────
  Total fluids : ___ mL/kg/day
  IVF          : [composition · rate mL/hr]
  TPN          :
    Dextrose   : ___% (GIR ___ mg/kg/min)
    Protein    : ___ g/kg/day
    Lipid      : ___ g/kg/day
    Additives  : [electrolytes / vitamins / trace elements — as stated]
  Enteral feeds:
    Type       : [EBM / PDHM / formula — specify brand/type]
    Volume     : ___ mL/kg/day  (or ___ mL q___ h)
    Route      : [PO / NG / OG]
    Fortifier  : [none / HMF — brand · concentration]
    Tolerance  : [good / vomiting / residual ___ mL / abdominal distension]
    Breastfeeding: [not attempted / at breast ___ times / NGT top-up]
  Electrolytes :
    Na ___ | K ___ | Cl ___ | Ca ___ | PO₄ ___ | Mg ___  mmol/L
  Triglycerides: ___ mmol/L
  Urine output : ___ mL/kg/hr  (24-hr total ___ mL)
  Stool        : [frequency / colour / consistency / blood]
  Blood glucose: [stable / hypoglycaemia episodes — lowest ___ mmol/L · management]
  FEN plan     : [feed advancement goal / electrolyte correction / GIR adjustment]

─── HAEMATOLOGY ────────────────────────
  Hb           : ___ g/dL
  Haematocrit  : ___%
  Platelets    : ___ × 10⁹/L
  WBC          : ___ × 10⁹/L   ANC: ___ × 10⁹/L
  Reticulocytes: ___%  [if documented]
  Coagulation  : PT ___ s / APTT ___ s / Fibrinogen ___ g/L  [if documented]
  Bilirubin    :
    TB         : ___ µmol/L  [or ___ mg/dL — specify unit]
    DB         : ___ µmol/L
    Age-specific threshold exceeded: [yes — action taken / no]
  Phototherapy : [none / single / double / triple / LED / fibreoptic]
                 [duration ___ hr · irradiance ___ µW/cm²/nm if known]
  Exchange Tx  : [none / indication / date / outcome]
  Coombs       : [not done / DAT positive — antibody type]
  Transfusions :
    pRBC       : [none / ___ mL/kg on [date] · pre-Hb ___ / post-Hb ___]
    Platelets  : [none / ___ mL/kg on [date]]
    FFP        : [none / ___ mL/kg on [date]]
  Haem plan    : [recheck bilirubin time / transfusion threshold / phototherapy wean criteria]

─── INFECTIOUS DISEASE (ID) ────────────────
  Sepsis risk  : [EOS / LOS / low risk — rationale]
  Antibiotics  : [name · dose mg/kg · route · frequency · day ___ of ___ planned]
  Antivirals   : [none / agent · dose · day ___]
  Antifungals  : [none / agent · dose · day ___]
  Cultures     :
    Blood      : [date sent / organism / sensitivity / result pending]
    CSF        : [date sent / WBC ___ / protein ___ / glucose ___ / culture result]
    Urine      : [date sent / result]
    Other      : [tracheal aspirate / surface swabs — result]
  Inflammatory markers:
    CRP        : ___ mg/L  [date]
    PCT        : ___ µg/L  [date]
    WBC trend  : [improving / worsening]
  Suspected focus: [EOS / LOS — bacteraemia / pneumonia / meningitis / UTI / fungal / viral]
  ID plan      : [de-escalation criteria / total antibiotic duration / repeat cultures]

─── METABOLIC / ENDOCRINE ──────────────────
  Thyroid      : TSH ___ / fT4 ___  [date / interpretation]
  Newborn screening (NBS): [pending / completed [date] / results — normal or abnormal items]
  Glucose management: [stable / GIR adjusted — current ___ mg/kg/min / insulin if used]
  Calcium      : [normal / supplementation — dose · route]
  Phosphorus   : [normal / supplementation]
  Vitamin D    : [supplementation ___ IU/day — started / not yet]
  Iron         : [supplementation ___ mg/kg/day — started [DOL] / not yet]
  Other        : [none / congenital metabolic concerns — as documented]

─── RENAL ──────────────────────────────
  Creatinine   : ___ µmol/L
  BUN          : ___ mmol/L
  Urine output : [see FEN — ___ mL/kg/hr]
  AKI stage    : [none / Stage 1–3 per neonatal KDIGO criteria]
  Renal med adjustments: [none / agents — dose modified]
  Renal plan   : [renal consult / drug level monitoring / fluid balance target]

─── SCREENING & FOLLOW-UP ──────────────────
  ROP          : [not yet due / due at PMA ___ wks / screened [date] — Zone ___ Stage ___
                  next exam [date]]
  Hearing (OAE/ABR): [pending / pass / refer — date]
  Newborn metabolic screen: [see Metabolic above]
  Developmental care: [skin-to-skin / kangaroo care / positioning / comfort measures —
                       as documented]
  Family update: [parents counselled — key points / bedside presence / barriers]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ASSESSMENT & PLAN

Overall status: [improving / stable / deteriorating]

Problem-by-problem plan:
  1. [Problem / Dx — ICD-10]
     Assessment : [trend, stability, acute concerns]
     Plan       :
       • Investigations  : [labs / imaging / timing]
       • Medications     : [name · dose mg/kg · route · frequency · duration]
       • Interventions   : [procedures / adjustments]
       • Goals / targets : [SpO₂ range / feed goal / bilirubin threshold / weight target]

  2. [Next problem — same format]
     …

Parental communication: [documented — summary / pending]
Discharge planning    : [not yet discussed / estimated discharge PMA ___ wks /
                         criteria to meet: feeds, apnoea-free ___days, weight ___g]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
⚕ PHYSICIAN REVIEW REQUIRED
This note was AI-generated from Thai NICU clinical narration.
All content — especially weight-based drug doses, ventilator
settings, electrolyte values, bilirubin thresholds, and
diagnoses — must be reviewed, corrected, and co-signed by
the attending neonatologist before being saved to the
official medical record.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

### Step 3 — Thai → English Terminology Correction Table

After the note, output a table of every translation or correction made:

| # | Thai input | Interpreted as | Standard NICU term | Risk tier | Confidence |
|---|---|---|---|---|---|
| 1 | คลอดก่อนกำหนด | preterm birth | Preterm neonate | 🟢 | High |
| 2 | ส่องไฟ | phototherapy | Phototherapy — confirm device type & irradiance | 🟡 | High |
| 3 | เจนต้า | gentamicin (phonetic) | **Gentamicin ___ mg/kg** — VERIFY dose & interval for GA/DOL | 🔴 | Medium |
| 4 | เซอร์แฟค | surfactant (phonetic) | **Surfactant ___ mg/kg** — VERIFY agent (poractant/beractant) & dose | 🔴 | Medium |

Flag every 🔴 row with **bold** and a VERIFY note. Flag if a drug dose cannot be confirmed as weight-based.

---

### Output quality rules

- Use formal English NICU/neonatal medical terminology throughout (no lay language).
- All medication doses must be in mg/kg (or µg/kg/min for inotropes), with route and frequency.
- Express SpO₂ targets appropriate for gestational age and respiratory support (e.g., 90–95% for preterm on supplemental O₂).
- Flag any lab value critically abnormal for gestational age (e.g., glucose < 2.6 mmol/L, bilirubin above phototherapy threshold for age/GA, pH < 7.20).
- Do NOT copy-paste filler phrases.
- Do NOT duplicate content across systems.
- If a NICU emergency pattern is detected anywhere in the input, prepend a bold **⚠ NICU EMERGENCY ALERT** block naming the specific concern before the note.
- Use `[NOT DOCUMENTED]` for every missing field — never guess or infer.

---

$ARGUMENTS
