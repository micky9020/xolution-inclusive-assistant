# Xolution Inclusive Assistant

**APPXOLUTION • IRIS 5 Hackathon • v0.4**

An accessible retail service desk for American Sign Language (ASL) users and staff. The prototype combines Sign-Speak's IRIS 5 Glance translation with a human-reviewed service workflow.

**Developer:** Miguel Angel Chavez Pimentel, Peru.

**Try the public prototype:** [Xolution Inclusive Assistant](https://xolution-inclusive-assistant.attentivemochi17.chatgpt.site)

![Free evaluation mode: recorded real IRIS 5 result](evaluation-screenshot.jpg)

## Free evaluation

No account, signup, personal video, or API key is required for the recorded-result workflow.

1. Open the public prototype or serve this repository locally.
2. Select **Replay order pickup** or **Replay item return**. These replay verified real API outputs from December 28, 2026, not a new API call.
3. Review the English text. Select a service need and simulate customer confirmation in this fictional scenario.
4. Confirm the request, edit the suggested reply if needed, and add it to the shared record.
5. Export the optional JSON transcript or clear the session.

## Live Sign-Speak integration

A visitor can supply their own **capped publishable key**. Do not commit or share keys. Live API calls may consume the visitor's credits.

- `POST /v1/sign/generations` using `slg.3.md` creates an AI-generated signing sample.
- `POST /v1/sign/translations` using `iris.5.glance` translates an authorized clip or a generated video.
- The app polls the corresponding job endpoint until completion.
- The result is shown for human verification; automatic purchases, refunds, or inventory actions are not performed.

For a local test, open the terminal in this repository and run:

```sh
python -m http.server 8000
```

Open http://localhost:8000 in your browser. Internet access is required for fresh Sign-Speak API requests; recorded evaluation runs without any API calls. Use only consented videos. The public demo does not supply a shared project API credential.

## Technical evidence

Two real synthetic avatar round trips completed using Sign-Speak free hackathon credits:

| Fictional input | Actual IRIS 5 output |
| --- | --- |
| Hello, I am here to pick up my order. | Hello, I'm here to pick up my order. |
| Can I return this item? | Can I return this thing? |

See [VALIDATION.md](VALIDATION.md) and [evaluation notes](evaluation-notes.txt) for model names, job references, limitations, and testing details. The examples preserved service intent in these two tests; they are **not** an evaluation of accuracy with human signers.

## Responsible design

- Explicit consent before sending an ASL clip to the provider.
- No key stored, logged, or included in the exported transcript by the app.
- Session data only in memory; export is optional. The provider processes live video submitted by the visitor.
- Language access is important: offer text alternatives and a qualified ASL interpreter when needed.
- This is a hackathon prototype, not a substitute for an interpreter or a guarantee of translation accuracy.

## Repository contents

- `index.html`: buildless responsive application, HTML/CSS/JavaScript.
- `VALIDATION.md`: completed technical validation and limits.
- `evaluation-notes.txt`: judge workflow and evidence.
- `evaluation-screenshot.jpg`: actual evaluation interface capture.

No dependencies or build step are required.

### Additional demo verification

A repeat of the return scenario also completed successfully (third real round trip). See [live-validation-screenshot.jpg](live-validation-screenshot.jpg) for the actual live result and [VALIDATION.md](VALIDATION.md) for its job IDs.

## Video walkthrough

[Download the 1:31 English demo video](Xolution_Inclusive_Assistant_IRIS5_Demo.mp4) (MP4, with AI narration and English subtitles). [Caption file](Xolution_Inclusive_Assistant_Captions.en.srt). The video shows the prototype, recorded outputs and the repeat synthetic signing sample; it does not claim accuracy on human signers.


The public YouTube version of the demo is available at https://youtu.be/ad_hVLnefMA (published December 28, 2026). The video demonstrates the synthetic-sample workflow described above.
