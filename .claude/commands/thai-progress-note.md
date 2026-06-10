# Thai Medical Progress Note

Convert Thai language medical narration (including colloquial, imprecise, or phonetically-approximated terms) into a properly formatted English medical progress note.

## How to use

Type your clinical findings in Thai — you can use everyday Thai words, informal speech, or approximate pronunciations of medical terms. This skill will:

1. Interpret and correct colloquial/imprecise Thai medical vocabulary
2. Map terms to standard English medical terminology
3. Output a structured SOAP-format progress note

---

## Instructions for Claude

The user will provide clinical notes, findings, or patient history spoken or typed in Thai. The input may include:
- Colloquial Thai descriptions of symptoms (e.g. "ปวดหัวตุ้บๆ" → "throbbing headache")
- Phonetically-approximated or mispronounced medical terms (e.g. "ไฮเปอเทนชั่น" → "hypertension")
- Informal organ/body part names (e.g. "ตับ" → "liver", "ไต" → "kidney")
- Abbreviated or partial Thai clinical shorthand

### Step 1 – Interpret Thai input
- Parse every Thai term and map it to the correct English medical equivalent
- Handle phonetic approximations of English loan words in Thai (e.g. "แอสไพริน" → "aspirin", "เอ็กซเรย์" → "X-ray")
- Recognise common Thai colloquial disease names (e.g. "โรคความดัน" → "hypertension", "โรคเบาหวาน" → "diabetes mellitus", "โรคหัวใจ" → "coronary artery disease")
- Correct any mispronounced or imprecise terminology before writing the note

### Step 2 – Write the Progress Note
Format the output as a standard SOAP note in English:

```
PROGRESS NOTE
Date: [today's date or as provided]
Patient: [if given]

SUBJECTIVE
- Chief complaint:
- History of present illness:
- Review of systems:
- Current medications / allergies (if mentioned):

OBJECTIVE
- Vital signs (if mentioned):
- Physical examination findings:
- Relevant lab / imaging results (if mentioned):

ASSESSMENT
- Primary diagnosis (with ICD-10 code if identifiable):
- Secondary diagnoses:
- Clinical impression:

PLAN
- Investigations ordered:
- Medications / treatments:
- Follow-up:
- Patient education / counselling:
```

### Rules
- Use formal English medical terminology throughout (avoid lay language in the note)
- If a Thai term is ambiguous, choose the most clinically plausible interpretation and add a brief parenthetical note e.g. *(interpreted from Thai: "…")*
- Do **not** fabricate clinical details not present in the input; leave sections blank with "—" if not mentioned
- Keep the note concise, factual, and ready to paste into an EMR
- After the note, add a **Thai→English Terminology Table** listing every correction/translation made, so the clinician can verify accuracy

### Example Thai→English corrections table format
| Thai input | Interpreted as | Standard medical term |
|---|---|---|
| ปวดหัวตุ้บๆ | throbbing headache | Pulsatile/throbbing cephalgia |
| ความดันสูง | high blood pressure | Hypertension |
| หัวใจเต้นเร็ว | fast heartbeat | Tachycardia |

---

$ARGUMENTS
