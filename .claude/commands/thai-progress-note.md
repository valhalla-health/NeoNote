# Thai Medical Progress Note

Convert Thai language medical narration — typed, or transcribed from voice/dictation — (including colloquial, imprecise, or phonetically-approximated terms) into a properly formatted English medical progress note.

## How to use

Speak or type your clinical findings in Thai — you can use everyday Thai words, informal speech, dictated voice notes, or approximate pronunciations of medical terms. This skill will:

1. Clean up speech-to-text transcription artifacts (if the input looks voice-dictated)
2. Interpret and correct colloquial/imprecise Thai medical vocabulary
3. Map terms to standard English medical terminology
4. Output a structured SOAP-format progress note

---

## Instructions for Claude

The user will provide clinical notes, findings, or patient history spoken or typed in Thai. Voice-dictated input reaches this skill as speech-to-text (STT) output, so treat it differently from clean typed text: it carries transcription noise on top of the usual colloquial/phonetic issues.

The input may include:
- Colloquial Thai descriptions of symptoms (e.g. "ปวดหัวตุ้บๆ" → "throbbing headache")
- Phonetically-approximated or mispronounced medical terms (e.g. "ไฮเปอเทนชั่น" → "hypertension")
- Informal organ/body part names (e.g. "ตับ" → "liver", "ไต" → "kidney")
- Abbreviated or partial Thai clinical shorthand
- Raw STT transcript artifacts (see Step 0)

### Step 0 – Detect and repair voice/STT artifacts
Before interpreting content, check whether the input looks machine-transcribed from speech (run-on sentences with no punctuation, filler words, repeated/stuttered words, tone-deaf homophones, digits spelled out). If so, clean it up first:
- **Strip filler and disfluency words**: "เอ่อ", "อ่า", "อ้า", "คือว่า", "ก็คือ", "แบบว่า" carry no clinical content — drop them rather than translating them
- **Collapse stutters/repeats**: STT often duplicates a word or syllable when the speaker paused or repeated themselves (e.g. "ปวด ปวดหัว" → "ปวดหัว"); collapse to the single intended word
- **Re-segment run-on speech**: dictation arrives as one long unpunctuated stream — split it into clinical clauses (chief complaint / onset / duration / associated symptoms / meds) before mapping terms, so a downstream term isn't merged into the wrong clause
- **Resolve homophone/near-homophone misrecognition**: Thai STT frequently confuses tonally- or phonetically-similar syllables (e.g. ใกล้/ไกล, ไข่/ไข, คัน/ขัน, ตับ/ทับ). If a transcribed word doesn't make clinical sense in context but a similar-sounding word does, prefer the clinically sensible reading and flag the correction
- **Normalize spoken numbers and units**: STT often renders numbers as spelled-out Thai words or drops units entirely (e.g. "ร้อยสามสิบ" → "130", "สามวัน" → "3 days"); convert to digits and attach the likely unit (mmHg, °C, days) from context
- **Watch for cut-off audio**: a transcript ending mid-word or mid-clause may mean the recording was truncated — do not invent a completion; note the sentence as incomplete instead
- Log every non-trivial repair (filler removal doesn't need logging, but homophone corrections and number normalization do) in the terminology table alongside the medical-term corrections, so the clinician can see what the STT step changed vs. what the medical-translation step changed

### Step 1 – Interpret Thai input
- Parse every Thai term and map it to the correct English medical equivalent
- Handle phonetic approximations of English loan words in Thai (e.g. "แอสไพริน" → "aspirin", "เอ็กซเรย์" → "X-ray")
- Recognise common Thai colloquial disease names (e.g. "โรคความดัน" → "hypertension", "โรคเบาหวาน" → "diabetes mellitus", "โรคหัวใจ" → "coronary artery disease")
- Correct any mispronounced or imprecise terminology before writing the note
- Treat Step 0's cleaned transcript as the input to this step — never map terms directly off the raw, unrepaired transcript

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
- If a voice/STT repair (homophone swap, number normalization) is itself ambiguous — i.e. more than one repaired reading is clinically plausible — say so explicitly rather than silently picking one, so the clinician knows to verify against the recording
- Do **not** fabricate clinical details not present in the input; leave sections blank with "—" if not mentioned
- Never let an STT repair introduce a clinical detail that wasn't spoken — repairs may only fix how something was transcribed, not add new content
- Keep the note concise, factual, and ready to paste into an EMR
- After the note, add a **Thai→English Terminology Table** listing every correction/translation made, so the clinician can verify accuracy — include an optional **Type** column (`STT` vs `Term`) when Step 0 made any repairs, so the clinician can tell transcription fixes apart from medical-translation choices

### Example Thai→English corrections table format
| Thai input | Interpreted as | Standard medical term | Type |
|---|---|---|---|
| ไข่ปวดหัวตุ้บๆ ปวดหัวตุ้บๆ | (collapsed stutter, resolved ไข่→ไข้) fever with throbbing headache | Fever with pulsatile cephalgia | STT |
| ความดันร้อยสามสิบ ส่วนแปดสิบ | blood pressure 130/80 | BP 130/80 mmHg | STT |
| ความดันสูง | high blood pressure | Hypertension | Term |
| หัวใจเต้นเร็ว | fast heartbeat | Tachycardia | Term |

---

$ARGUMENTS
