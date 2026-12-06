# Optional AI add-on (both applications)

**Status: experimental, off by default, not validated.** The rest of each application works offline and sends nothing anywhere. The AI features are not offline: when you switch them on and consent, the text, photographs and files you choose are sent over the internet to the provider you picked.

## What it does
- **AMR-LEARN** (Laboratory page, Image tab, below the trained-model card): "AI second opinion on the photo". The uploaded photograph is sent to a general-purpose AI service. The reply is structured: photo quality, visible morphology, hypotheses to test (with what supports and argues against each), what a photograph cannot determine, and confirmatory tests.
- **AMR-WATCH** (Overview page, Ask tab): "AI assistant for surveillance questions". A typed question and pasted aggregate evidence are sent. The reply lists the evidence as supplied, alternative explanations, missing data, suggested checks and cautions.

## Chat and file attachments (added 26 November 2026)
Under the structured answer in both applications is a chat. You can ask follow-up questions (the earlier answer and, in AMR-LEARN, the photograph stay in the conversation), and attach photographs, PDFs or text files (TXT, CSV, TSV, JSON, MD) so the AI can read and interpret them. Limits: four files per message, 8 MB per PDF, 12 MB per message, 16 questions per conversation; attachments older than three questions are not re-sent. The chat needs your own provider key (not the free allowance); PDFs need OpenAI, Google Gemini or Anthropic Claude. Files are read in the browser tab, sent only to the provider you chose after you tick consent, and never stored; photographs are re-saved without camera metadata. Chat answers appear as they are written (streaming); Stop or Esc halts one and keeps the part already received. In AMR-LEARN the attach button also adds the application's own result text for the photo. Also in the chat: a reading-level switch (student, technologist, clinician), answers that end with "Basis and what would change this" and name guidelines only as "to verify", a "Quiz me on this case" button, an automatic row/column/duplicate check of attached CSV or TSV files (done in the app, not by AI), and in AMR-LEARN a "Compare AI with the app's result" button that lists which AI possibilities appear in the app's own result text. A plan for measuring the AI is in docs/AI_EVAL_PLAN.md (not yet run). Alt+C jumps to the question box. The conversation can be saved as a text file, and Save report makes a single HTML file (structured answer plus conversation) that opens in any browser and can be printed to PDF. Answers are shown separately from every result in the application and are not validated.

## Every AI route in the files
1. **AI second opinion (AMR-LEARN) and AI assistant (AMR-WATCH), with chat:** the panel described above. Providers: OpenAI, Google Gemini, Anthropic Claude, or an address you enter. Sends what you choose: the photograph or evidence text, your questions and any attached files. Needs your own key and a consent tick for each session.
2. **Older explanation layer (both applications):** a separate, Anthropic-only option that rewrites a Laboratory interpretation in plain words. The same key also feeds the "Ask AMR Intelligence" explanation (it sends the signal evidence and your question to Anthropic and shows the reply as plain text). The key box for this older layer is not reachable from the version 1.0 interface, so these two features cannot be switched on by a user; the code remains in the files. If the key box were reached, it needs a consent tick and your own key, sends the organism, the results entered and the rule-engine finding to Anthropic, and displays the reply as plain text.
3. **Live fetch of Zenodo record details (both applications):** an optional button that contacts zenodo.org to read the record's public metadata. It sends no user data.
4. **Server connection (both applications, Overview page):** an optional box where an administrator can connect the application to their own server address. When connected, it sends requests (including, for the explanation features, signal evidence) to that address only. It is off unless you enter an address and sign in, and no server is provided with this release.
Nothing else in either application contacts an outside service.

## Plain statements
- The simulated-provider tests show that requests, limits, errors and display work. They say nothing about the accuracy or safety of AI answers, and the plan in `docs/AI_EVAL_PLAN.md` has not been run.
- Do not enter or attach real patient data or anything that identifies a patient.
- Anything the application stores in the browser (notes, ticks, settings, and the optional AST quality-control log) is not encrypted. The Manual has a button that clears it.
- The AST quality-control log is a practice and research feature using target ranges you enter. It is not a substitute for your laboratory's QC procedure or the current EUCAST or CLSI quality-control tables.

## What it does not do
- It does not change the trained model, the rules, the detectors, any alert, threshold or audit record, and it cannot declare an outbreak.
- Its answer is never combined with the trained model's result into one confidence.
- It is not validated for microbiology identification or surveillance decisions. Do not use it for clinical decisions.

## Providers and keys
OpenAI, Google Gemini, Anthropic Claude, or any service with an OpenAI-compatible address (including a local server). You choose the provider, enter a model name your account can use (the "List my models" button can show them) and paste your own API key. The key is held in memory in the browser tab only, sent only to the provider you chose, and never written to storage, exports or the audit trail. Your provider bills your account. Without the optional gateway there is no free allowance, so every user needs their own key; Google Gemini offers a free-tier key (see https://ai.google.dev/gemini-api/docs/pricing), but on that tier Google may use what is sent to improve its products, so send only non-sensitive photos or text. Requests go directly from your browser to the provider.

## Privacy
- Nothing is sent until you open the panel, tick the consent box and press the button.
- A photograph is re-saved at reduced size as JPEG, which removes camera metadata such as location.
- Do not include patient-identifiable information in photographs, notes or questions.
- Check your provider's data-retention terms.

## Free allowance (administrator option)
An administrator can run the separate, optional gateway (not part of this repository) which holds one provider key on a server and gives each browser a small number of free requests. The address is set in one line near the top of the AI code in each HTML file (`AI9_GATEWAY`). When it is empty, only the bring-your-own-key option is shown. The per-browser counter is a courtesy limit, not a security boundary.

## What was checked
Request formats (including multi-turn history and attachments for each provider), key handling, consent, error messages, limits and display were checked against simulated provider servers (a mock for each provider and for the gateway). Live calls to each provider depend on your own account and model names. The accuracy of AI answers was not evaluated.
