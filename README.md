# LatheLab — HCI edition

An AI-enhanced educational CNC lathe backplotter for TSM 2400, extending the original Lathe G-code Visualizer for an HCI design project. The original `parser.js` is unchanged. This is an educational preview, not a CNC controller or safety validator.

## Run or deploy

- To try the rule-based version locally, extract the ZIP and double-click `index.html`. Keep all five JavaScript/CSS/HTML source files alongside each other (see the file map below).
- Alternatively, run `python -m http.server 8000` from this folder and open `http://localhost:8000`.
- For GitHub Pages, create a **new** repository (e.g. `lathe-ai-tutor`), upload all files from the extracted folder to its root (not inside an additional nested folder), commit to `main`, then open **Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save**. Open the site URL GitHub provides. Do not overwrite the original class repository.
- No npm installation, build step, server, or API key is required for the offline tutor. GitHub Pages provides HTTPS for supported browser AI.

## What is genuinely AI?

The default Explain, Review, Practice and offline Ask AI responses are deterministic: a glossary and original parser diagnostics. They do **not** use a trained model. The optional **Ask AI → Enable browser AI** path invokes the browser's actual on-device `LanguageModel` Prompt API (Gemini Nano in supported desktop Chrome). It uses a real generative model, not scripted responses. Availability depends on Chrome version, browser policies, supported hardware, language, and model download. Try a current supported desktop Chrome over HTTPS; Firefox and many other browsers do not implement this API. The first setup may download a large model. If unavailable or a request fails, the UI identifies the rule-based fallback. The application has no remote AI endpoint. See [Chrome Prompt API](https://developer.chrome.com/docs/ai/prompt-api) and [hardware requirements](https://developer.chrome.com/docs/ai/get-started).

The model receives the selected source line, nearby source, up to five parser findings, selected state, explanation preferences and question. It does not edit code or operate equipment. The app makes no external AI requests, has no analytics, and does not persist chat or feedback. Chrome manages model installation and its browser services independently. The feedback buttons record only the current UI selection, not a dataset or training signal. The practice quiz is selected from commands in current source; explanations are self-selected levels, not automatic learner modeling.

## Features

- Original X/Z backplot, stock/chuck schematic, input, playback, line highlighting, readouts, zoom and NC export.
- Explain: follows the simulated source block or inspects a manually chosen source line, with modal motion context, three explanation levels, and hints-first/reveal controls.
- Review: links original parser errors, warnings and notes to source lines. An example intentionally omits S on the first explicit G01 line, demonstrating the existing classroom rule. The original sample also reports a schematic rapid-path check; neither sample is a verified machining program.
- Practice: multiple-choice questions selected from the current source, instant feedback and session score.
- Ask AI: offline glossary chat and optional on-device generative chat, source labels, cancellation, clear chat and graceful fallback.
- Hide tutor: returns to two-panel simulator. No automatic code changes or machine actions.

## HCI demonstration (3–5 minutes)

1. Introduce the original student tool and the problem: novice learners may see a path without understanding the code or the meaning of a warning.
2. Step through the sample to the first G01, show linked explanations, choose Hints first and reveal the explanation. Demonstrate learner control and reduced cognitive effort.
3. Open Review and load the classroom error example (after saving any work). Show how the original parser stops and how the tutor explains the source line; distinguish deterministic findings from AI suggestions.
4. Open Practice and answer one question. Show feedback rather than automatic correction.
5. Open Ask AI, enable browser AI on a compatible device beforehand, and ask a conceptual question. Show the generated label and safety caveat. If unsupported, honestly demonstrate the offline mode and explain that real model inference is optional and untested on that device.
6. Hide the tutor to illustrate user agency. Discuss the limitations and a possible future evaluation using student comprehension, task time, usability ratings and trust calibration; do not claim those outcomes have been measured.

## Safety and limitations

The underlying parser is deliberately limited to a subset of Haas-style two-axis lathe G-code and classroom rules. Unsupported commands can halt interpretation; coordinate systems, offsets, real tool geometry, actual machine home, controller settings, removed stock, cutting physics and collision envelopes are incomplete or unavailable. Neither absence of parser errors nor a model response makes a program safe to run. The model can hallucinate. Verify with course material, instructor, controller graphics and physical setup before machining. Hints do not constitute corrected machining instructions. No model output is automatically applied.

## File map

- `index.html`, `style.css`: original application layout with tutor interface and responsive additions.
- `parser.js`: original parser, byte-for-byte unchanged.
- `app.js`: original simulator plus a small event/read interface for tutor synchronization and line inspection.
- `tutor-core.js`: deterministic command glossary, contextual explanations, warning hints and quiz selection.
- `tutor.js`: tutor UI and optional browser model integration.
- `test-tutor.cjs`: Node-based core assertions (`node test-tutor.cjs`).

## Verification

JavaScript syntax checks and Node core assertions; Chromium browser smoke test of the page with assets inlined because the test environment blocked localhost navigation; playback, hints/reveal, diagnostic demo, quiz, offline chat, hide/show, empty code and mobile width checked. A stubbed browser model verified enable/prompt/disable wiring; no live model download or real inference was tested. GitHub Pages deployment has not been performed. No classroom usability study was conducted.
