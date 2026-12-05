# Final pilot release approval gates

**Status: pending. Do not publish, announce or deploy without the author's final approval.** Check each item against the actual hosted candidate; a source check alone is not enough.

## Content and ownership

- [ ] Author approves the dark original signature, approved light signature, panorama, mosaic and final page appearance in both themes.
- [x] Provenance recorded: the Mina signature is the creator’s personal handwritten work; the Malmö panorama was generated with ChatGPT for this project. The light signature is a recolour of the original.
- [ ] Author confirms publication rights for the mosaic and other project assets and approves final attribution/licence wording in [COPYRIGHT.md](COPYRIGHT.md). The copyright status of AI-generated elements is not assumed.
- [ ] Native Swedish business-language reviewer checks all questions, results, recommendation and report paths. Source-level SV/EN editorial review is complete, including the 5 December clarification of unknown controls; final rendered-language review remains pending. No native validation is claimed.
- [ ] Author approves the rule-based, AI-assisted-development and pilot-feedback disclosures, plus the indicative/non-audit limitations.
- [ ] Confirmed GitHub profile opens correctly. LinkedIn/email remain absent until real details are provided and approved. Feedback stays voluntary.

## Functionality and business quality

- [x] Static/simulated regression suite: 78/78 passed on 5 December 2026. Historical suites test their historical files; 13 pilot-specific tests run against the current pilot.
- [x] Twelve fictional industry scenarios executed and documented; low/high/medium, unknown, partial/absent controls, equal scores and insufficient coverage covered.
- [ ] Real Swedish companies or informed volunteer testers judge recommendations, plan feasibility and industry language. Specifically review the contradictory profile/readiness cases S04 and S07.
- [ ] Manually complete and edit an assessment in both languages and both themes; verify state, exports, reset and offline use in a real browser.
- [ ] Verify on-screen results, copied summary, TXT, standalone HTML and browser PDF carry the same score, controls, ideas and plan.

## Accessibility and rendering

- [ ] Keyboard-only navigation, focus order/visibility, skip link, validation and modal behaviour tested in a real browser.
- [ ] Screen reader labels, heading order, live status and report reading order checked with assistive technology.
- [ ] Contrast measured for dark/light states and controls, including focus and error states; reduced motion checked.
- [ ] Both themes and major screens inspected at 1440 × 900, 1024, 768, 430, 390, 360 and 320 px, plus zoom and text spacing.
- [ ] Actual Swedish and English PDF output inspected with background graphics on/off. Verify page background, margins, pagination and structure. Do not claim PDF/UA or full WCAG 2.2 AA compliance without evidence.
- [ ] Real-browser tests above remain open: Browser Use blocked the local `file:` URL on 5 December 2026 and explicitly prohibited alternate routes. An authorized manual review is required.

## Hosting, privacy and production security

- [x] Bilingual privacy notice updated to distinguish local answers from GitHub Pages visitor-IP logging; GitHub’s current documentation and privacy statement are linked.
- [ ] Author approves the privacy notice and determines any applicable GDPR notice/role obligations for GitHub Pages visit metadata; legal compliance is not inferred from code.
- [x] Local `pilot-release` folder contains exactly the public `index.html` and nine requested Markdown files; no development HTML, source build, private prompts or internal conversations were found. Relative links resolve, and a common credential-pattern scan found no matches. This is a bounded inspection, not a guarantee against every possible secret.
- [ ] Confirm the eventual public repository contains only these approved files before committing or enabling Pages.
- [ ] Review GitHub Pages terms/limits and the proposed `minaflow-888` repository name; author chooses public visibility.
- [ ] After deployment, verify HTTPS, actual requests and storage, Pages IP logging notice, response security headers and the optional external GitHub link.
- [ ] Confirm the expected URL, offline behaviour and ability to correct or withdraw the pilot if an issue appears.
- [ ] Author provides explicit final user acceptance and release approval **before** any deployment or public announcement.

## Known issues and open decisions

- **Confirmed:** The questionnaire does not flag disagreement between profile AI use and readiness answers (S04/S07). Scores deliberately remain unchanged; decide whether a future non-scoring warning is warranted after feedback.
- **Confirmed:** Catalog and qualitative benefits are illustrative; real business constraints and outcomes are unverified.
- **Pending:** Native Swedish review, current pilot browser/PDF/accessibility verification, visual sign-off, mosaic and other asset-rights confirmation, copyright attribution/licence approval and GitHub Pages privacy/security assessment.
- **Contact:** GitHub profile confirmed; professional email and LinkedIn not supplied, and no placeholder links are displayed.

**Release decision:** Not yet cleared for public publication. The safest next sequence is author visual/content approval → native-language and accessibility/browser/PDF review → small voluntary business user acceptance → hosting/privacy/security review → explicit final approval → deployment and live verification.
