# Technical validation — December 28, 2026

Real test with Sign-Speak free hackathon credits:
- Input (fictional): Hello, I am here to pick up my order.
- Generated sign video via POST /v1/sign/generations, model slg.3.md; completed job slggen_a0bd095f665b4bf3833cce176aa886db.
- Initial attempt to translate by referencing provider file_id returned HTTP 404 file_not_found.
- Retried using the provider's HTTPS output video link, with POST /v1/sign/translations and model iris.5.glance. Completed.
- Output: Hello, I'm here to pick up my order.
- Dashboard balance after test: USD 99.98 in free credits, 0.083 credits used by the validation key from a cap of 8. No out-of-pocket payment.
- Version 0.3.1 updates the automatic round-trip button to use the verified URL input method. It does not expose signed URLs or credentials in this repository.
- This is a synthetic avatar round-trip test, not clinical or linguistic research and not an assessment of performance with human signers. Human confirmation remains required.

## Second real round-trip
- Input (fictional): Can I return this item?
- Sign-Speak generation: slggen_a485249d4a3841319c83556100b1a1fb, model slg.3.md.
- IRIS 5 translation: slrtx_933a548915144ca4ab65aa46eb2fef90, model iris.5.glance.
- Output: Can I return this thing?
- Result retained the return intent in this synthetic example. No human signer evaluation was performed.
- Account balance after both tests: USD 99.96 in promotional free credits. Validation key consumed 0.149 credits from its 8-credit rolling limit. No out-of-pocket charge.

## Evaluation mode (v0.4)
The public evaluation can replay both recorded real API results and exercise intent confirmation, reply, session export and reset without a key or API calls. Replay is explicitly labeled as recorded and uses no personal data. The fresh API path remains available with a visitor-supplied capped publishable key, with explicit consent for personal videos. No entrant-owned credentials or signed video URLs are shipped. Do not represent recorded outputs as fresh live inference. A shared server-backed judge credential has not been configured.

## Third real round-trip, captured for the demo
- Input (fictional): Can I return this item?
- Generated signing video: slggen_a37a39050cf4489ca9b30d285f133059, model slg.3.md.
- Translation: slrtx_1e085ddcf10a4f67bf1197a996765a5c, model iris.5.glance.
- Output: Can I return this thing?
- Original generated video duration: 2.1 seconds. It is an AI-generated signing sample, not a recording of a human test participant.
- Account balance after this demonstration: USD 99.94 promotional balance, validation key 0.223 credits used out of 8. No out-of-pocket charge.
- The actual screenshot is saved as live-validation-screenshot.jpg. The video walkthrough uses the generated signing sample and authentic interface screenshots.
