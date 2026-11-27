# M04 — Image Processing & Quality Validation

## 1. Purpose
Prepare crop photographs for model inference and reject images that are unsuitable for reliable analysis.

## 2. Functional requirements
1. Accept JPEG/PNG/WebP within configured size limits.
2. Validate MIME type and actual file signature.
3. Enforce file size and image dimension limits.
4. Decode image safely and normalize orientation.
5. Detect blur, underexposure, overexposure and very low resolution.
6. Detect whether a plant/leaf is likely visible when a suitable model is available.
7. Provide retake guidance.
8. Resize and normalize images using the model's exact preprocessing pipeline.
9. Strip unnecessary EXIF metadata, especially precise GPS metadata, from stored public derivatives.
10. Preserve original only under a defined private retention policy.

## 3. Processing pipeline
`Upload -> security validation -> decode -> orientation correction -> quality checks -> resize/normalize -> inference-ready image`

## 4. Quality outcomes
- `accepted`
- `retake_blurry`
- `retake_dark`
- `retake_overexposed`
- `unsupported_format`
- `too_large`
- `cannot_decode`
- `plant_not_detected` (only if detector exists)

Quality checks are screening signals, not proof that an image contains a disease.

## 5. API contract
`POST /api/v1/images/validate` (multipart upload)

Example response:
```json
{
  "image_id": "img_123",
  "quality_status": "accepted",
  "checks": {
    "blur": "pass",
    "exposure": "pass",
    "resolution": "pass"
  },
  "retake_message": null
}
```

## 6. Security
- Verify file signature rather than trusting filename.
- Randomize storage names.
- Store images privately.
- Restrict image access by owner/role.
- Apply upload rate limits.
- Never execute uploaded content.
- Set retention/deletion policy.

## 7. Acceptance criteria
- Invalid and oversized files are rejected safely.
- Poor-quality images receive understandable retake guidance.
- Preprocessing is identical between training/evaluation and inference.
- GPS EXIF is not exposed in public derivatives.
- Image processing failures return structured errors.

## 8. Hackathon priority
P0: file validation, size limits, decode, resize and basic blur/exposure checks.
P1: leaf/plant detection.
P2: advanced segmentation and lesion localization.
