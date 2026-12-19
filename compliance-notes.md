# Compliance notes

## 1. Project
- Project: Apex Tree Service website (design preview)
- Files covered: index.html, storm-damage.html, tree-removal.html, stump-grinding.html, book.html
- Date: December 19, 2026

## 2. WCAG version and target
WCAG 2.2, level AA met by design; AAA contrast targeted on body text.

| Criterion | Level | Status |
|---|---|---|
| 1.1.1 Non-text content | A | Hero SVG has title; decorative icons aria-hidden; crew photo slots labelled |
| 1.3.1 Info and relationships | A | Landmarks (header, nav, main, footer), one h1, h2 per section, label for/id on every field, fieldset/legend on radio and checkbox groups |
| 1.4.3 / 1.4.6 Contrast | AA / AAA | See audit below |
| 2.1.1 Keyboard | A | All controls are native links, buttons and inputs |
| 2.4.1 Bypass blocks | A | Skip link to main |
| 2.4.7 / 2.4.11 Focus visible / not obscured | AA | 3px outline; scroll-padding-top keeps targets clear of the sticky header |
| 2.5.8 Target size | AA | Buttons, menu, options and radios at 44 to 48px |
| 3.3.1 / 3.3.2 Errors and labels | A | Required fields marked, aria-invalid set, error text in a live status region |
| 4.1.2 Name, role, value | A | Menu and FAQ buttons use aria-expanded and aria-controls |
| 4.1.3 Status messages | AA | Tree checker result, ZIP check and form status are aria-live |

## 3. Color contrast audit (luxury black and metal version)
| Text / background | Ratio | Result |
|---|---|---|
| Ink #F2F2F2 on charcoal #1B1B1C | about 15:1 | AAA pass |
| Soft text #B9B9BC on #1B1B1C | about 8.8:1 | AAA pass |
| Walnut #D9A273 (kickers, links) on #1B1B1C | about 7.7:1 | AAA pass |
| Dark text #111111 on metal buttons (darkest stop #A3A9AE) | about 7.4:1 | AAA pass |
| Metal heading text, darkest stop #A9AFB4 on #1B1B1C | about 6.9:1 | AAA for large text |
| Input borders #8A8A8F on #161617 | about 4.6:1 | Passes 3:1 non-text |
| Hero text over photo | Dark overlay keeps the photo under text near #1B1B1C | Pass, recheck with real drone footage |

## 4. Keyboard navigation flow
Skip link, logo, menu button (under 960px), nav links, header estimate button, hero buttons, tree checker checkboxes, result "Request this visit" (prefills the form and moves focus to Name), service "Get a quote" links, ZIP input and button, FAQ buttons, form fields in reading order, submit, footer links. Escape closes the mobile menu and returns focus to the menu button.

book.html: skip link, header, storm call link, service checkboxes, day radio group (arrow keys move between days; each day has a full spoken name such as "Tuesday, December 22"), time-of-day radio group, contact fields, home yes/no radios, notes, submit. Errors are announced in a polite live region and focus moves to the first missing item. After sending, focus moves to the "Request sent" heading.

## 5. Screen reader testing
Not yet run on a real reader. Structure was built for NVDA and VoiceOver (landmarks, labelled regions, live regions). Run both before launch.

## 6. Known limitations and remediation
- In-page anchor links do not carry target="_top", because they scroll within the page; adding it would reload the parent when embedded. Any link to a separate page on the site will get target="_top" when those pages exist.
- Forms post to FormSubmit (free) and fall back to a prefilled email link if sending fails. Needs one-time activation from the Apxtree@outlook.com inbox.
- book.html takes requests only. It does not block taken times; the owner confirms each one. A scheduling app (Jobber or Housecall Pro) can replace it later.
- Business facts (email, license, years, rating, service area, crew names and credentials) are dashed placeholders.
- Hero uses a stand-in Pexels forest photo with a slow drift; a Pause motion button meets 2.2.2 and motion stops under prefers-reduced-motion. Drone video drops in via HERO_VIDEO.
- Metal gradient text falls back to solid color in forced-colors mode.
- Manual screen reader pass pending.

## 7. Reviewer
Claude (automated build review). Owner review pending.
