# Status flag (contextual incident marker)

Cross-product pattern for the sign-in screens of every application integrated with Anclora Identity. It replaces
inline message blocks about the Identity path (access refused, e-mail not verified, exchange failed, membership required…)
with a compact warning icon next to the **Continue with Anclora Identity** action. CSS: `src/components/status-flag.css`
(`@anclora/design-system/components/status-flag.css`).

## Rules

1. **Out of flow.** The flag is absolutely positioned inside `.ac-status-flag-anchor` (the action wrapper) at its inline end
   and the message is a floating bubble above it. Showing, hiding or changing the flag **never changes the height or width
   of the form and never moves another element**. The sign-in card keeps its original dimensions, and adding Identity must
   not introduce a vertical scrollbar on desktop.
2. **Only when there is an incident.** No incident → the flag is not rendered. The action, its label and its size are the
   same with and without a flag.
3. **Reveal and dismiss.**
   - Pointer: bubble while hovering the icon, hidden when the pointer leaves.
   - Keyboard: bubble while the icon has focus (`:focus-visible`), hidden on blur; `Esc` also hides it.
   - Touch (`hover: none`): a tap on the icon toggles `data-open="true"`; a tap anywhere else, `Esc` or blur closes it.
4. **Accessible.** The trigger is a real `<button type="button">` with an `aria-label` that carries the message title and
   `aria-describedby` pointing at the bubble (`role="tooltip"`, non-interactive text only). The same message is also rendered
   once in a visually hidden `role="status"` node (`.ac-status-flag__sr`) so screen readers announce the incident without
   hovering. The trigger has a 44px touch target (24px visual), a visible focus ring and `cursor: help`. Never colour alone:
   the glyph is an alert icon.
5. **Product identity, not product CSS.** Colour comes from tokens: `--status-flag-tone` (icon/border; defaults to the
   semantic warning token, `data-tone="danger|info"` available), optionally `--status-flag-surface`, `--status-flag-text`,
   `--status-flag-border`. Both themes, every locale (messages are product copy, wrap with `overflow-wrap`), RTL-safe logical
   properties, reduced motion and forced-colors are handled in the CSS.
6. **Messages are product copy**, short (≤ 2 sentences) and translated into every locale the product ships.

## Markup contract

```html
<div class="ac-status-flag-anchor">
  <a class="…existing action…">Continue with Anclora Identity</a>
  <!-- rendered only while there is an incident -->
  <span class="ac-status-flag" data-tone="warning" data-open="false">
    <button type="button" class="ac-status-flag__trigger" aria-label="<title>" aria-describedby="idf-msg">
      <svg aria-hidden="true">…alert glyph…</svg>
    </button>
    <span id="idf-msg" role="tooltip" class="ac-status-flag__bubble"><message></span>
    <span role="status" class="ac-status-flag__sr"><message></span>
  </span>
</div>
```

Runtime (consumer-owned, ~25 lines in any framework): on `click` of the trigger with `pointerType === "touch"` toggle
`data-open`; on `pointerdown` outside, `keydown Escape` and `blur` set it to `false`. Hover and focus need no script.

## Consumers

CleanSheet, PurgeDoc, Impulso, Advisor AI, Data Lab, GuestHub, Nexus, EnergyScan and ShiftImport render this pattern on
their sign-in screens. Each keeps its own tokens, typography and copy.
