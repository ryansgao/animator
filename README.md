# Animator: handwriting, curves and colour

**Try it: https://ryansgao.github.io/animator/** (works in any modern browser, phone included). [Demo video (100 s)](https://ryansgao.github.io/animator/demo.mp4)

Animator is a CS 61A (Fall 2026) project: every drawing is a short program in Gleam. Its `draw` function returns a
list of `Path`s, and the app animates them stroke by stroke, like a pen. The interpreter that runs the code is part
of the app and runs entirely in your browser.

## What my extension adds

Before it, a drawing could only be straight `Line`s in colours the app chose, and the language had no text.

| New | What it does |
|---|---|
| `Text(at, "HELLO", size)` | Writes words by hand, letter by letter and stroke by stroke, in a single-stroke font made for the app. |
| Strings, `<>`, `show(n)` | Strings are now part of the language (lists of character codes, so `case` can take them apart); `<>` joins them and `show(n)` writes a number, so a drawing can write live values. |
| `Arc(center, radius, from, to)`, `Curve(start, control, end)` | Round shapes, animated along their length. |
| `Tint(shape, hue)` | Draws any shape, text included, in any colour. |
| `sin(deg, scale)`, `cos(deg, scale)` | Place points around a circle. |

## Try it in 30 seconds

1. **Drag the shape slider** under the drawing: the flower gets more petals, and the number in the title changes with them.
2. **Edit the code**: change `"BLOOM: "` on line 4 to your name, then press **↺ Restart** to watch it written by hand.
3. **Open the menu** at the top: the extension demos (bloom, handwriting, spirograph, title card) come first, the
   course's original examples (straight lines only) after them.

The **? About** button brings the introduction back, and the **Built-ins** panel under the code lists every shape
and function, with the extension's new ones first. Edits are saved in your browser; **⟲ Reset code** puts a demo back to its original.

This repository holds only the built site (`index.html`, `animator.css`, `app.mjs`).
