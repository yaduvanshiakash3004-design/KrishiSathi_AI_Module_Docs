# M02 — Multilingual & Voice Engine

## 1. Purpose
Make crop-health information understandable in farmers' preferred languages and support voice interaction where feasible.

## 2. MVP language scope
- Hindi
- English
- Additional languages only after end-to-end quality checks.
The architecture must not claim support for a language until UI strings and agricultural terminology have been reviewed.

## 3. Functional requirements
1. Store farmer's preferred language.
2. Localize navigation, buttons, validation and system messages.
3. Translate diagnosis explanations and approved advisory content.
4. Preserve scientific disease names alongside local-language explanations.
5. Maintain a controlled glossary for crop, pest, disease and treatment terminology.
6. Optional speech-to-text for farmer questions.
7. Optional text-to-speech for advisory playback.
8. Cache approved translations to reduce latency and cost.
9. Provide a fallback when translation is unavailable.
10. Allow users to report unclear translations.

## 4. Translation safety
- Disease labels and chemical/product details must not be freely altered by generative translation.
- Numeric dosage, units, waiting periods and safety restrictions must be immutable structured fields sourced from approved content.
- Never translate an unsupported treatment into an apparently approved recommendation.
- Mark machine-translated content where expert review has not occurred.
- Keep original source text and translation metadata.

## 5. Suggested architecture
`UI language selector -> language service -> glossary / approved translation cache -> translation provider -> review/fallback`
Optional voice flow:
`Audio -> speech-to-text -> intent/question -> knowledge retrieval -> response -> text-to-speech`

Possible technology: AI4Bharat/IndicTrans2 or another evaluated Indic-language service; browser/device speech capabilities may be used for a prototype. Benchmark actual quality before selecting.

## 6. API contracts
- `GET /api/v1/languages`
- `POST /api/v1/language/translate`
- `POST /api/v1/voice/transcribe`
- `POST /api/v1/voice/speak`

Example translation request:
```json
{
  "text": "Inspect the lower leaves for dark lesions.",
  "source_language": "en",
  "target_language": "hi",
  "domain": "crop_advisory"
}
```

Example response:
```json
{
  "translated_text": "निचली पत्तियों पर गहरे धब्बों की जाँच करें।",
  "target_language": "hi",
  "review_status": "machine_translated"
}
```

## 7. Data
- `languages`: code, display_name, enabled, reviewed.
- `translation_cache`: source_hash, source_language, target_language, translated_text, glossary_version, review_status.
- `agri_glossary`: term_id, crop, domain, language, approved_translation.

## 8. Acceptance criteria
- Language choice persists between sessions.
- Core farmer workflows are fully usable in each enabled language.
- Disease names and safety-critical numbers remain consistent.
- Translation failure falls back to original text with a clear notice.
- Voice is optional and does not block the text workflow.

## 9. Hackathon priority
P0: Hindi/English UI strings and approved advisory text.
P1: text translation service and cached glossary.
P2: speech-to-text and text-to-speech.
