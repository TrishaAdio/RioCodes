# Motion Specification

Motion in RioCodes reports state. Nothing moves for decoration, nothing moves that the user didn't cause or need to know about.

Three rules govern every animation:

1. **Under 320ms unless it's a full-surface transition.** Anything slower makes a fast machine feel slow.
2. **Nothing animates twice.** One element, one moving property per interaction. No simultaneous slide + fade + scale + colour.
3. **Reduced motion is a real mode, not a stub.** Under `prefers-reduced-motion` or Windows "Show animations off", every transform is replaced by a 90ms opacity fade. State still reads; nothing travels.

## Tokens

```css
--rio-dur-instant: 90ms;   /* hover, press, focus */
--rio-dur-fast:   140ms;   /* tooltips, dropdowns, small reveals */
--rio-dur-base:   220ms;   /* cards, panels, tabs */
--rio-dur-slow:   320ms;   /* dock resize, surface swap */
--rio-dur-entry:  560ms;   /* splash logo draw only */

--rio-ease:       cubic-bezier(0.2, 0.8, 0.2, 1);    /* default, decelerating */
--rio-ease-in:    cubic-bezier(0.4, 0.0, 1, 1);      /* exits */
--rio-spring:     cubic-bezier(0.34, 1.4, 0.64, 1);  /* dock, approval cards */
```

`--rio-spring` overshoots ~4%. It is permitted on exactly two things: the agent dock changing width, and an approval card arriving. Overshoot everywhere reads as a toy.

## Inventory

| # | Trigger | Motion | Duration | Ease |
|---|---|---|---|---|
| 1 | App launch | Mark strokes draw left→right via `stroke-dashoffset`, converge, wordmark fades up 6px, attribution fades in | 560 + 140 + 140 | `--rio-ease` |
| 2 | Splash → Home | Splash cross-fades out; the mark keeps its position and scales 1 → 0.42 into the home hero slot | 320 | `--rio-ease` |
| 3 | Home cards | Three action cards stagger up 10px, 40ms apart | 220 | `--rio-ease` |
| 4 | Recent list | Rows fade in, 24ms stagger, capped at 6 rows then instant | 140 | `--rio-ease` |
| 5 | Open project | Home fades out, shell fades in, rail slides 12px from left | 320 | `--rio-ease` |
| 6 | Dock state change | Width interpolates; content reflows once at the end, not per frame | 320 | `--rio-spring` |
| 7 | Rail hover | Icon 0.72 → 1.0 opacity; 2px accent bar scales Y from centre | 90 | `--rio-ease` |
| 8 | Command bar open | Backdrop blur 0→8px, panel scale 0.96→1 + opacity | 140 | `--rio-ease` |
| 9 | Command results | List content swaps with opacity only. Rows never reorder visibly | 90 | linear |
| 10 | User message sent | Card scales 0.98→1, fades, composer clears | 140 | `--rio-ease` |
| 11 | Rio thinking | Three 3px dots, opacity 0.3↔1, 160ms offset each. Replaced by real text the instant the first token lands | loop | `ease-in-out` |
| 12 | Token streaming | Text appends. **No per-character typewriter.** A 2px accent caret pulses at the tail at 1.1s | — | — |
| 13 | Tool card appears | Slides up 8px + fades. Stacked siblings do not re-animate | 220 | `--rio-ease` |
| 14 | Tool running | 2px `--rio-flow` bar travels the card's top edge, 1.2s loop, indeterminate | loop | linear |
| 15 | Tool done | Progress bar fades; status glyph cross-fades to `✓`; card height settles once | 140 | `--rio-ease` |
| 16 | Tool failed | Left border cross-fades to `--rio-danger`. **No shake.** | 140 | `--rio-ease` |
| 17 | Tool group collapse | Height to the summary row, contents fade at 60% of the duration | 220 | `--rio-ease` |
| 18 | Approval arrives | Slides up 12px, amber left border wipes downward 0→100% height, focus moves to it | 220 | `--rio-spring` |
| 19 | Approval resolved | Amber border cross-fades to accent (ran) or faint (skipped); card collapses to one line | 220 | `--rio-ease` |
| 20 | Diff stats land | `+48 −2` counts roll from 0 over 220ms. Only on first paint of the card | 220 | `--rio-ease` |
| 21 | Edit applied | Applied line range in the open editor flashes `--rio-accent-soft` → transparent | 560 | `--rio-ease` |
| 22 | Hunk applied | Row height collapses out of the review list, remaining rows shift up | 220 | `--rio-ease` |
| 23 | Session reverted | Reverted file rows sweep left and out, 30ms stagger, then the count updates | 220 | `--rio-ease-in` |
| 24 | Stop pressed | Button cross-fades to a filled square, running tool bars fade, "Stopped" appears | 140 | `--rio-ease` |
| 25 | Rate limited | Countdown digits cross-fade; a ring around the number depletes as an SVG arc | 1s tick | linear |
| 26 | Toast | Slides up 16px from bottom-right, holds 4s, fades. Max two stacked | 220 / 140 | `--rio-ease` |
| 27 | Modal | Backdrop fades to `#0009`, panel scales 0.97→1 | 140 | `--rio-ease` |
| 28 | Tab switch | Content opacity swap only. Tabs never slide | 90 | linear |
| 29 | Panel resize drag | 1:1 with the pointer, no easing, no transition during drag | — | — |
| 30 | Focus move | Ring scales 1.04→1 and fades in | 90 | `--rio-ease` |

## Explicitly rejected

- Typewriter character-by-character streaming. It is slower than the model and it lies about latency.
- Shake on error. Once is cute, the fortieth time is hostile.
- Spinners over 24px. Long work gets a progress bar with a label, not a bigger spinner.
- Parallax, blur-on-scroll, animated gradient backgrounds behind content, particles.
- Bouncing anything on hover.
- Animating the editor viewport. Code never moves except when the user scrolls.
- Sounds. Optional, off, and only if they earn their place later.

## Performance floor

- `transform` and `opacity` only. Never animate `width`/`height`/`top`/`left` except the dock and collapsing cards, which get `will-change` for the duration and have it removed after.
- Streaming appends are batched to one DOM write per animation frame. A fast model must not be able to thrash layout.
- Any list over 200 rows virtualises before it animates.
- Target: 60fps during a live stream with three tool cards running on integrated graphics. If a motion can't hold that, the motion is cut, not the frame rate.

## Reduced motion

Detected from `prefers-reduced-motion: reduce`, which Electron wires to the Windows setting. Also forceable via `rio.reduceMotion`.

Behaviour: all durations collapse to `--rio-dur-instant`, all transforms drop, `#14` and `#11` become static, `#20` counts appear at final value, `#1` shows the completed mark with no draw. Nothing becomes invisible or unreachable.
