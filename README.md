<div align="center">

# See It Differently

**Five short, optional experiences that show how everyday design creates, or removes, barriers.**

3 December · International Day of Persons with Disabilities

[**Live site →**](https://see-differently.vercel.app) &nbsp;·&nbsp; [Sources](#sources) &nbsp;·&nbsp; [Accessibility](#accessibility)

<img src="docs/img/hero.png" alt="The site's first screen: the headline 'See it differently.' in bold white and electric lime on black, with a short purpose statement and two buttons." width="860">

</div>

---

## What it is

A single-page awareness website made for **SSN YRC Mega Online Activity 2026: Website Development** (Youth Red Cross Awareness Calendar). It is for students and the general public, and especially for anyone who builds, organises or shares things.

The idea: **the barrier is in the environment, not in the person.** Each experience lets you try a barrier, then switch to the same thing designed well. The visual motif is *glitch to clarity*: text and layout start distorted and resolve crisply when the barrier is removed.

> These simulations show **barriers**. They do not show the lived experience of disability.

## The five experiences

Each one starts with the barrier **on**, has a small task, a **Barrier on / Barrier removed** toggle, a **Turn off this effect** button, and a "what removes this barrier" note.

| # | Experience | Barrier | Fix |
|---|---|---|---|
| 1 | **Low vision**: bus timetable | Blur and low contrast (adjustable sliders) | High contrast, larger text |
| 2 | **Colour vision**: route map | Protanopia, deuteranopia and tritanopia filters | Labels and patterns, not colour alone |
| 3 | **Keyboard only**: sign-up form | Mouse blocked, scrambled focus order, no focus ring | Logical order, visible focus |
| 4 | **Hand tremor**: tiny buttons | Wobbling pointer, very small targets | Large targets with tolerance |
| 5 | **Screen reader**: reading order | Visual order differs from DOM order | Logical structure, alt text |

<table>
<tr>
<td width="50%"><img src="docs/img/exp1-low-vision.png" alt="Experience 1 with the barrier on: a blurry, low-contrast bus timetable with blur and contrast sliders." ></td>
<td width="50%"><img src="docs/img/exp2-colour.png" alt="Experience 2 with the barrier removed: a transit map where each line has a text label and a distinct pattern, shown through a green-blind simulation."></td>
</tr>
<tr>
<td align="center"><sub>1 · Low vision, barrier on</sub></td>
<td align="center"><sub>2 · Colour vision, barrier removed</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/img/exp5-reading-order.png" alt="Experience 5: a mock event page next to a list of what a screen reader would announce, in DOM order."></td>
<td width="50%" align="center"><img src="docs/img/mobile.png" alt="The site on a phone-sized screen, with no horizontal scrolling." width="240"></td>
</tr>
<tr>
<td align="center"><sub>5 · What a screen reader announces</sub></td>
<td align="center"><sub>Works on a 375 px phone screen</sub></td>
</tr>
</table>

## Also on the page

- **Respectful-language guide**: do and don't pairs, with "ask first" as the rule
- **Five everyday actions**: accessible documents, alt text, offering help only when asked, clearing walkways, captions, plus a pledge builder
- **Rights in India**: a short, sourced note on the Rights of Persons with Disabilities Act, 2016 (no prevalence numbers, because none were sourced)
- **Glossary** and a **Sources** list; every fact carries a source tag

## Run it

It is one self-contained file. No install, no build, no internet needed.

```text
Double-click index.html
```

Works from `file://`. System fonts only, with no external dependencies.

## Accessibility

The site is judged against its own message, so it is built to be accessible:

- Semantic landmarks, one `h1`, ordered headings, and a **skip link**
- Full keyboard operation with a clearly **visible focus ring** on light and dark backgrounds
- ARIA only where needed (`aria-pressed` toggles, `role="status"` feedback)
- `prefers-reduced-motion` respected: with it on, experiences start off and nothing animates
- **Turn off all effects** in the header, and **Turn off this effect** in every experience
- No flashing content; effects never trap focus or block navigation
- High-contrast palette (white and electric lime on near-black), 44 px tap targets, no horizontal scroll at 375 px

## Built with

Plain **HTML, CSS and JavaScript** in a single file. Original SVG and CSS art only: no frameworks, no images, no 3D, no stock photos. The README screenshots are captures of the site itself.

## Sources

United Nations DESA (International Day of Persons with Disabilities), UN Convention on the Rights of Persons with Disabilities, India Code (RPwD Act, 2016), W3C WCAG 2.2, W3C WAI (images and captions), UN disability-inclusive language guidelines, and the Government of India Department of Empowerment of Persons with Disabilities. Full links are in the page's **Sources** section.

## Notes

- **Educational awareness only.**
- Please have this content reviewed by a person with lived experience or the college's disability support office before wider use.
- The timetable, map, form and event page are invented examples. No Red Cross emblem or symbol is used.

---

<div align="center">

Built by **Vignesh**, SSN College of Engineering, for SSN YRC Mega Online Activity 2026

</div>
