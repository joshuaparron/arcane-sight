# Arcane Sight · Player First

Open Arcane-Sight-PlayerFirst.html in a modern browser. The data and WebAssembly are embedded. Use Replay #69870 for an offline example. For tournament preparation, choose date, region and event type, paste numeric Omnidex player IDs, click Use roster and set Seats to total expected attendance. Extra seats and players without usable history take the field prior. Loading a new external event requires network access and public Omnidex data. Manual IDs are processed locally. Changing the date detaches an event-linked roster. Apply manual changes with Use roster.

Players shows the three leading choices per entrant. Click an ID for its full distribution. The timeline includes archive entries that may be excluded from modeling. The field export reports fractions and expected seats. The player export has one column per supported deck. The matchup adjustment is applied to the prior.

## Reproduce

From this directory with Node 22 or later run

    node build.js
    node test.js

The first command rebuilds the standalone file one directory above the source, checking original overlap, roster uniqueness and probability mass. The second executes the embedded JavaScript and WebAssembly with a minimal DOM stub, compares every held-out replay to the bundled scores and tests roster behavior. This is not a browser layout test.

The inherited Rust module supplies the roster-free population prior, matchups and original comparison. To recompile it, install the wasm32-unknown-unknown target and run cargo build --locked --release --lib --target wasm32-unknown-unknown. Pass the resulting wasm file to node build.js as its first argument. The player model is implemented in web/player.js. Running the native Rust binary alone gives the original model.

## Method and evidence

For archetype k, each entrant's empirical Bayes estimate is (alpha * prior[k] + weighted picks[k]) / (alpha + sum of weighted picks). Each eligible list contributes 2^(-age in days / half-life), multiplied by carry for the previous season. Only earlier complete events passing the season and card filters contribute. A player's past picks can also contribute to the population prior. Unseen archetypes are unsupported. The field is the mean over all seats. Expected seats can be fractional. Pairing estimates ignore Swiss records and repeat avoidance.

The player search minimizes entrant-weighted multiclass Brier loss over 60 combinations on early PRD. The field prior uses its original Rust tuning. The selected player settings are alpha 0.5, half-life 21 days and carry 1. Pre-November 20 replays use reference settings. The in-app Rust search only recalculates field settings. Validation scores remain fixed to the bundled study.

Event-weighted mean overlap for no roster / original roster / Player First was 29.11% / 39.74% / 41.98% on 58 late PRD events and 13.26% / 23.85% / 25.04% on six CBL events. Overlap sums the smaller forecast and observed share per deck. It is not individual accuracy. All six CBL events include the opening date. Final attendees stand in for registration lists. Dropouts, partial registrations and new releases may change performance. These small gains have not been tested for statistical significance.

Inherited snapshot through December 20, 2026. The archive links to Omnidex, Fractal of Insight and Grand Archive Stats. PTM and RDO are samples. The December 10 event 69869 is treated as PRD. The app assumes CBL for future dates and does not download updated history or rules.
