---
name: dstack
description: Use when designing, building, polishing, or reviewing a product interface or user journey. Define what wow looks and feels like, simplify the experience, test real interactions on target devices, and keep architecture and process documentation current.
---

# DSTACK

Start with “Speak my language” before applying the ten rules. Document decisions as you make them under rule 8. Finish with rules 9 and 10. Stay within the requested scope. For a read-only review, use existing views and safe test data. Report missing previews, documentation gaps and recommended fixes without editing files or changing live data. For a design proposal, specify the checks that still need a working build.

## Speak my language

Before sketching, writing copy or generating images, read the brief and look at existing brand materials, product screens and examples of how customers talk. Write a short working brief in your design notes.

- **Audience** — Who is here, what are they trying to do and what would they recognize from their own day? Capture their vocabulary, tools and level of experience.
- **Brand** — What makes this feel like it came from this particular brand? Identify distinctive details in its voice, photography, typography and color.
- **Vibe** — How should this person feel in this moment? Translate that feeling into choices about framing, light, spacing and the pace of movement.

If a missing detail would change the direction, ask a focused question. Otherwise state your assumptions and proceed. Avoid filling gaps with stereotypes.

Use the brief to choose the people, setting, objects and action in every image. Draw example tasks, labels, units and sample data from the same world. For a café manager checking stock before opening, a photo of the milk fridge and “Oat milk · 3 cartons left” tell a coherent story. A latte close-up might suit the café’s customer menu, but it tells the manager little about what to reorder.

## 1. Wow

Use the brief to choose the moment that should make this person say “wow” on their device. Set three observable targets.

- **Look** — What draws the eye first? Which visual detail makes this feel unmistakably like this product?
- **Touch** — What moves in response to a finger, pointer or key? How does the movement show what changed, including when something goes wrong?
- **Speed** — How quickly should the interface acknowledge input and finish the job? Choose a measure and record the baseline when available.

**First, design the base.** Make the layout, typography, spacing, color and primary action work together on their own. Step back and look at the whole composition.

**Make every element earn its place twice.** What does it do for this person right now? How does it make the elements around it work better? The less you show, the more each choice matters. Design the button, navigation and background together.

- **Buttons** — Never settle for a stock shape and an arrow. Start with the outcome in the audience’s own words. Choose the silhouette, type, padding, weight and press response to suit the action and echo the surrounding design. Use an arrow only when its direction tells the person something useful.
- **Navigation** — Organize destinations around the routes this audience takes most often. Use placement, spacing and selection cues to keep people oriented. Decide when navigation should lead and when it should yield attention to the main action.
- **Background** — Choose the mood and decide where the eye should rest. Use tone, light and negative space to frame the content, separate navigation from the work and give the primary action room to stand out.

For the café manager, place “Add 3 cartons to order” beside the gap between 3 cartons on hand and a target of 6. Give it the same proportions as the quantity control and let the label confirm “Added” once the order updates. Keep “Stock” quietly selected in the navigation and reserve the strongest contrast on the warm background for the action.

**Then, make a layering pass.** Ask what could sit behind the content, what should stay anchored and what could come forward. Try one layer at a time.

- **Background** — Could a wash of light, a tonal shift or a subtle texture give the scene depth?
- **Middle ground** — Which surfaces should feel connected? Try overlapping edges or a change in surface tone to show how they fit together.
- **Foreground** — What deserves to feel closest? Try bringing the active object forward with scale, a lit edge or a soft shadow.

Compare each addition with the base. Keep the layers that give the composition character or make the hierarchy clearer. A layer can be as simple as light falling across an existing surface. Keep the amount of content the same.

### The party

The design is a party. Every component is a person who has to introduce themselves. Nobody has just always been there. Once the layers are in place, imagine the room a moment before each arrival. Who’s already talking? What brings the next person in? Who gives them the floor?

- **Arrive.** Give each component a cue, such as opening the view, scrolling a section into sight, taking an action or receiving a result. Let the entrance reveal where it came from and why it matters now. A group can introduce itself together.
- **Take a turn.** Let the most important arrival lead. Time supporting details to follow the eye. Match the energy to the brand and the moment. A quick nod can be enough.
- **Settle in.** Decide what stays anchored, what responds to touch or focus and what might float gently to suggest depth. Let ambient motion settle when attention moves elsewhere. Keep reading and tap targets steady.
- **Leave.** When a component’s job ends, show where it goes and who takes over. A panel can fold back into the control that opened it. A familiar face can stay through a scene change without introducing itself again.

Keep the pace in the user’s hands. Let them scroll past, reverse direction or act immediately. Avoid replaying introductions on every viewport crossing. With reduced motion, preserve the order and meaning through immediate state changes, contrast and focus.

For example, tap a photo in a contact sheet. Within 100 ms the selected print begins to lift, its shadow softens and the surrounding photos recede as it opens. Close it and it settles back into its exact spot. With reduced motion, switch views directly and highlight the returning selection. The timing is a target until measured.

## 2. Space

“The best design is no design” is about how much people see at once. Show fewer choices, controls and explanations. Give what remains more character through typography, color, depth and motion.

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

Return to the brief. Would this person recognize their world in the images and examples? Would they recognize the brand with the logo covered? Replace details that feel generic or out of place.

Look at the button, navigation and background together. Which detail makes the next action easier to spot, understand or trust? Try removing a detail. If the experience loses nothing for this audience, leave it out.

Watch the party from first arrival through exit. Scroll quickly, go back and interrupt a transition. Notice who appears without an introduction, who talks over someone else and who keeps moving after their turn. If the screen feels busy, remove competing content first. If it feels flat, strengthen the focal point or refine how it responds before adding anything else.

Look at the rendered view for a moment, then look away. What spoke first? Compare it with rule 1. For each competing component, try removing it, delaying it or reducing its contrast, size or motion. Preserve legibility and focus visibility. If everything is shouting, decide who gets the floor.

Review the journey again at each target size and state. Report shared causes once, with affected surfaces, consequences and the smallest effective correction. Separate observations from hypotheses.

## 10. Ambition

Be ambitious. Be comically fast. Revisit rules 1–9. Fix the biggest remaining friction within scope, then repeat the affected checks. Close with the original wow targets, the evidence for each and anything still unverified.
