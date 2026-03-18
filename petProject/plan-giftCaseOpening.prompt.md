## Plan: CS2-Style Gift Case Opening Site

Build a standalone one-page gift case-opening experience mimicking CS2's case mechanics. Users spin a gallery of identical-looking presents, receiving real gifts or landing on fakes (which auto-correct to nearby real gifts). Each spin costs one "roll" currency earned via promocodes. When all gifts are obtained, a special final gift is revealed. All progress saves to LocalStorage.

### Steps

1. **Create `index.html` structure** with:
   - Header showing rolls balance and obtained presents count
   - Vertical scrollable/rotatable gallery container with ~12–15 present items
   - "Roll" button (disabled when rolls = 0)
   - Promocode input form to add rolls
   - Modal/overlay for gift reveal animations

2. **Implement present data model** (`presents.js`):
   - Array of real gifts with names, descriptions, and rarity colors
   - Final special gift (revealed when all others obtained)
   - Generate fake presents to fill gallery gaps
   - Track which presents are real vs. fake

3. **Build gallery rotation system** (`gallery.js`):
   - Smooth spinning animation with CSS transforms
   - Random spin duration (2–4 seconds) and destination
   - Collision detection: if landing on fake, smoothly shift to nearest real present
   - Disable button during spin to prevent multiple rolls

4. **Create currency & storage system** (`storage.js`):
   - LocalStorage keys: `rolls`, `obtainedPresents` (array of IDs)
   - Load state on page load, initialize if missing
   - Save after each roll, promocode, or gift obtained

5. **Add promocode validation** (`promocodes.js`):
   - Hardcoded list of valid codes mapping to roll amounts
   - Form validation and feedback (success/error messages)
   - Prevent duplicate code usage

6. **Style layout** (`style.css`):
   - Mobile-first vertical layout
   - Smooth transitions and animations
   - Responsive design optimized for portrait orientation

### Further Considerations

1. **Present count trigger**: Track `obtainedPresents.length` vs. real gifts count. When equal, next roll reveals the special gift automatically and removes it from rotation permanently.

2. **Fake present behavior**: Should landing on fake trigger an audio cue or brief shake animation before auto-correcting, or silent correction?

3. **UI feedback**: Consider adding a "recently obtained" notification/history panel showing last 3–5 gifts opened.