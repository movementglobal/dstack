---
name: dstack
description: Use when designing, building, polishing, or reviewing a product interface or user journey. Define what wow looks and feels like, simplify the experience, test real interactions on target devices, and keep architecture and process documentation current.
---

# DSTACK

Start with rule 1. Document decisions as you make them under rule 8. Finish with rules 9 and 10. Stay within the requested scope. For a read-only review, use existing views and safe test data. Report missing previews, documentation gaps and recommended fixes without editing files or changing live data. For a design proposal, specify the checks that still need a working build.

## 1. Wow

Before sketching or coding, write down who is doing what, on which device, and the moment that should make them say “wow.” Set three observable targets.

- **Look** — What should the eye find first? What can disappear?
- **Touch** — What should happen under a finger, pointer, or keyboard, including when something goes wrong?
- **Speed** — How quickly should the interface acknowledge input and finish the job? Choose a measure and record the baseline when available.

For example, a commuter saving a draft on iPhone sees Save above the keyboard, feels the tap register within 100 ms, and can retry offline without retyping. The time is a target until measured.

## 2. Space

Start empty. Add an element only when you can name the decision or action it supports right now. Keep it permanently visible only if everyone using this view needs it every time. Reveal the rest at the point of need. Keep safety warnings and essential controls discoverable.

Start with Untitled UI spacing. Use the project's matching tokens, typically 4–8 px within a group, 16 px between controls and 24–32 px between sections. Give cards one job. Skip decorative stats, pill clusters and repeated explanations. Put occasional settings behind a vertical ellipsis on hover and keyboard focus, with a visible touch equivalent.

Polish the main navigation first. Check the active destination, hit areas, press response, hover timing and focus ring against the background. Use theme tokens, softly differentiated surfaces and reduced-motion support. Reuse shared primitives. Every new component must follow the same spacing, color, type, interaction and accessibility conventions.

## 3. Proof

Keep a runnable, sign-in-free way to exercise every changed view. Reuse a local component workshop or fixture route. If missing, create a development-only preview in a dedicated folder when implementing. Render the production components with synthetic data and controllable service responses. Keep the preview out of production and leave real authentication intact. Record the launch command and exact view in the project docs.

Open it. Click, tap, type and tab through the actual journey. Trigger slow loading, empty data, failure, retry and success where relevant. Verify the resulting state, including after reopening when persistence matters. Run automated checks too. A fixture can prove UI behavior only. Verify real integrations separately within authorized access.

Capture the steps, environment, observed result and evidence such as a screenshot, trace or timing. If a required check is blocked, name the gap and keep release readiness open. Never claim a click, device or result you didn't observe.

## 4. Titles

Use one clear word for every UI title. “Invoices” beats “Manage all your invoices.” Never use sentence titles or an eyebrow above a heading. Put essential guidance beside the decision it informs. Give actions precise labels such as “Send invoice” and icons accessible names.

## 5. Devices

Choose device, browser and input combinations from usage data or the intended audience. State assumptions when data is missing. Test how people actually hold, scroll and navigate the product.

On iPhone Safari, expand and collapse the browser bars, open the keyboard, scroll to the last item and reach the final action above the safe area. Try one-handed navigation and Back. Replace a long desktop sidebar when it puts destinations out of reach. On desktop, check keyboard order, pointer states and zoom. Label emulation clearly. A narrow desktop viewport cannot verify mobile browser behavior.

## 6. Story

Walk from arrival to completion and back. At every step, make it obvious where I am, what I can do next and what just changed. Use visual hierarchy, selection, progress and feedback to answer those questions. Introduce choices as they become relevant. Preserve work through errors and give people a clear way back.

## 7. Simplicity

After it works, try to deliver the same behavior with 30% less new implementation code. Compare the first working version with the simplified version. Remove duplicate state, unnecessary wrappers and one-off variants first. Keep tests, clarity, accessibility and error handling intact. Rerun the same journey and checks. If further cuts weaken the result, keep the clearer version and say why.

## 8. Memory

Maintain one authoritative guide in the repository and one chronological change log. Reuse existing homes or start with `ARCHITECTURE.md` and `CHANGELOG.md`. As you build, update both maps in the guide.

- **Architecture graph** — Map the whole codebase at module level, including entry points, dependencies, data stores and external boundaries. Link nodes to their source.
- **Process map** — Trace each journey from trigger through decisions and state changes to success, failure and recovery. Show where responsibility passes between modules.

Use the repository's diagram format or Mermaid. Mark unknowns explicitly. Log when, what and why as decisions land. At merge, reconcile both maps and the log with the resulting code, including removals. Record a merge only when it happens.

## 9. Quiet

Look at the rendered view for a moment, then look away. What spoke first? Compare it with rule 1. For each competing component, try removing it, delaying it or reducing its contrast, size or motion. Preserve legibility and focus visibility. If everything is shouting, decide who gets the floor.

Review the journey again at each target size and state. Report shared causes once, with affected surfaces, consequences and the smallest effective correction. Separate observations from hypotheses.

## 10. Ambition

Be ambitious. Be comically fast. Revisit rules 1–9. Fix the biggest remaining friction within scope, then repeat the affected checks. Close with the original wow targets, the evidence for each and anything still unverified.
