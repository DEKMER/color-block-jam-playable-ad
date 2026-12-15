# One Move Away! | HTML5 playable ad

**[Watch the gameplay video (35.5 s)](https://github.com/DEKMER/color-block-jam-playable-ad/raw/refs/heads/main/gameplay.mp4)** · **[Download the playable (432 KB)](https://github.com/DEKMER/color-block-jam-playable-ad/raw/refs/heads/main/index.html)**

A mobile puzzle ad built around one question. Can a player understand the first move without a tutorial screen?

Open the downloaded `index.html` in a browser and drag the yellow block down through its matching gate. Use a finger or mouse to guide all ten characters home. Everything runs offline in one file. Only the optional **Play Now** store link needs a connection.

## Designing the first 30 seconds

The yellow block starts directly above an open lane. A hand traces the short path to the exit and disappears as soon as the player takes over. Three blocks can leave in one slide each, giving the player room to experiment.

The remaining shapes share lanes on a 7 × 7 board. A player can drag around a corner in one continuous gesture, move a piece aside to free another, or pause for a hint based on the current board. The challenge comes from the order of moves. There is no countdown or forced loss.

Clearing the board reveals a victory card with separate **Play again** and **Play Now** actions. The video shows a complete scripted solve, including a blocked move and recovery.

## Building for mobile

| Constraint | Implementation |
| --- | --- |
| Small download | 432,262 bytes including artwork, fonts and sound synthesis |
| Responsive input | Pointer events, collision checks along the drag path and interruptible exit animations |
| Portrait and landscape | Canvas 2D with a separate static layer and partial redraws |
| Sound | Web Audio starts after interaction and pauses when hidden |

The production build passed 15 offline browser scenarios across Chromium and WebKit. All 1,260 seeded hint playthroughs reached victory. Chromium sustained 60 fps during measured drags. Some WebKit exit animations ran below target. Tests used desktop browsers with emulated mobile viewports. Physical phones and live ad SDKs remain unverified.

## Credits

Independent portfolio concept by [DEKMER](https://github.com/DEKMER), inspired by the color-matching mechanic of *Color Block Jam*. Original puzzle, characters, artwork and sound design. No affiliation with or endorsement by Rollic Games or Zynga. The referenced title belongs to its respective owners.

Lilita One and Fredoka are embedded under the SIL Open Font License. License text is included in the HTML.
