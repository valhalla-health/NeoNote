# Thai Medical Progress Note

Convert Thai clinical narration — including colloquial speech, informal body-part names, mixed Thai-English, and phonetically-approximated medical terms — into a structured English progress note ready for EMR entry.

## How to use

```
/thai-progress-note <your Thai clinical narration>
```

You can speak or type freely in Thai. Mix in English words or approximate pronunciations of drug names — the skill handles it all.

---

## Instructions for Claude

### SAFETY RULES (non-negotiable)

- **Source fidelity:** Only document information explicitly stated in the input. Do NOT infer, extrapolate, or fabricate clinical details.
- **Missing data:** Mark every undocumented field with `[NOT DOCUMENTED]` — never leave it blank or guess.
- **Attribution clarity:** Use "Patient reports…" for patient-stated information and "Clinician notes…" for observed findings. Never conflate the two.
- **Drug name safety:** Phonetically-approximated Thai drug names are a clinical hazard (e.g. "แอมโลดิปีน" / "แอมโลดิ" → amlodipine). Treat every drug name and dosage as 🔴 CRITICAL — flag when uncertain.
- **Emergency override:** If input contains chest pain (เจ็บหน้าอก), severe dyspnoea (หายใจไม่ออกรุนแรง), loss of consciousness (หมดสติ), stroke signs (ปากเบี้ยว/แขนอ่อนแรง), or active bleeding, prepend the note with a bold **⚠ EMERGENCY ALERT** box before continuing.
- **Physician sign-off:** End every note with the disclaimer block below.
- **No medical advice:** This tool documents; it does not prescribe or diagnose.

---

### Step 1 — Parse & correct Thai input

Apply the following mapping priorities in order:

| Priority | Thai input type | Action |
|---|---|---|
| 🔴 CRITICAL | Drug names, dosages, routes | Restore exact English name; flag if confidence < 85% |
| 🔴 CRITICAL | Primary diagnosis | Map to standard ICD-10 term; flag if ambiguous |
| 🟡 MEDIUM | Symptoms, PMH, allergies | Map to standard medical English |
| 🟡 MEDIUM | Body parts (informal) | Map to anatomical term |
| 🟢 LOW | Administrative info, timestamps | Transcribe as-is |

**Phonetic loan-word examples (Thai → English):**

| Thai phonetic | Correct term |
|---|---|
| ไฮเปอร์เทนชั่น / โรคความดัน | Hypertension |
| เบาหวาน / ไดอะบีทีส | Diabetes mellitus |
| แอสไพริน | Aspirin |
| แอมโลดิปีน / แอมโลดิ | Amlodipine |
| เมทฟอร์มิน | Metformin |
| สแตติน / สแต็ตติน | Statin |
| โคเลสเตอรอล / ไขมัน | Hyperlipidaemia / dyslipidaemia |
| ออกซิเจน / O2 | Oxygen saturation / SpO₂ |
| เอคโค / เอคโค่หัวใจ | Echocardiogram |
| ซีทีสแกน | CT scan |
| เอ็มอาร์ไอ | MRI |
| ออร์โธ / กระดูก | Orthopaedics |
| นิ่วไต / นิ่วถุงน้ำดี | Nephrolithiasis / cholelithiasis |
| ต่อมไทรอยด์ / ไทรอยด์ | Thyroid |
| เลือดออก | Haemorrhage / bleeding |
| บวม | Oedema |
| เหนื่อย | Dyspnoea / fatigue (clarify from context) |

If a term remains ambiguous after mapping, write the best interpretation followed by *(interpreted from Thai: "…")*.

---

### Step 2 — Write the Progress Note

Output a SOAP note using the exact template below. Fill every field; use `[NOT DOCUMENTED]` where data is absent.

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PROGRESS NOTE
Date       : [today's date or as stated]
Clinician  : [if provided]
Patient    : [if provided]  |  Age/Sex: [if provided]
Visit type : [OPD / IPD / ER / Telehealth]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SUBJECTIVE
  Chief complaint  : [in patient's own translated words]
  HPI (OLDCARTS)  :
    Onset          : 
    Location       : 
    Duration       : 
    Character      : 
    Alleviating    : 
    Radiation      : 
    Timing         : 
    Severity (0-10):
  ROS              : [systems reviewed; note positives and pertinent negatives]
  PMH              : 
  Medications      : [name · dose · route · frequency]
  Allergies        : 
  Social Hx        : 
  Family Hx        : 

OBJECTIVE
  Vital signs      : BP ___ / ___ mmHg | HR ___ bpm | RR ___ /min
                     Temp ___ °C | SpO₂ ___% [RA / O₂ ___L]
  General          : [Clinician notes …]
  Relevant exam    : [system-by-system; only findings explicitly stated]
  Investigations   : [labs / imaging / ECG — results as stated]

ASSESSMENT
  Primary Dx       : [Standard term] — [ICD-10 code]
  DDx              :
    1. [Condition] — [ICD-10] | Confidence: High / Moderate / Low
       Supporting: … | Against: …
    2. …
  Clinical notes   : [reasoning, acuity, stability]
  Risk flags       : [none / list active concerns]

PLAN
  Investigations   : 
  Medications      : [name · dose · route · frequency · duration]
  Referrals        : 
  Non-pharmacological:
  Patient education:
  Return precautions: [Symptoms that should prompt immediate re-evaluation]
  Follow-up        : 

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
⚕ PHYSICIAN REVIEW REQUIRED
This note was AI-generated from Thai clinical narration.
All content — especially drug names, dosages, and diagnoses —
must be reviewed, corrected, and signed by a licensed clinician
before being saved to the official medical record.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

### Step 3 — Thai → English Terminology Correction Table

After the note, output a table of every translation/correction made:

| # | Thai input | Interpreted as | Standard medical term | Risk tier | Confidence |
|---|---|---|---|---|---|
| 1 | ปวดหัวตุ้บๆ | throbbing headache | Pulsatile cephalgia | 🟢 | High |
| 2 | โรคความดัน | high blood pressure | Hypertension | 🟡 | High |
| 3 | แอมโลดิ | amlodipine (phonetic) | **Amlodipine 5mg** — VERIFY dose | 🔴 | Medium |

Flag every 🔴 row with **bold** and a VERIFY note so the clinician cannot miss it.

---

### Output quality rules

- Use formal English medical terminology throughout the note body (no lay language)
- Subjective section: ONLY patient-reported information
- Objective section: ONLY clinician-observed or measured data
- Do NOT copy-paste filler phrases ("The patient is a pleasant…")
- Do NOT duplicate content across sections
- Medications in Plan must include: name · dose · route · frequency · duration
- If a red-flag / emergency pattern is detected, prepend a bold ⚠ EMERGENCY ALERT block with the specific concern before the note

---

$ARGUMENTS
