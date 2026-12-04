# Overtime Justice Help — Quiz-First Variant (Version C)

Static GitHub Pages rebuild of the client's supplied file
(`Option_C_-_Quiz_First.html`), converted into our current
framework format. A third data-center overtime variation —
"quiz first": the quiz sits at the top of the page, with a pay
stub explainer underneath. Built from the overtime checklist
build (`github-overtime-justice-help-checklist-landing-page/`).
HTML + CSS only, no PHP.

## Update — 2026-12-04: brought up to the Denver lander's standard

- **Base files:** his 17:25 upload (`index-1f740bab.html` /
  `style-b73f42c7.css`), the current live page at
  overtimejusticehelp.com/quiz/ — this version IS live now
  (the Nov 30 build came from the file alone). His live edits
  carried over: the client's pixel (249210042119489) in place
  of the framework pixel, the form embed now nf_24b83b6d...
  (formId 21 — the same form the checklist and Version A pages
  run on), the header and footer now carry the KENNEDY-logo.webp
  image instead of the text wordmark, favicon + og:image.
- **Hero image:** the same text-free "Bonus Left Out" worker
  photo as the Version A page — the wide 16:9 crop
  `dc-worker-wide.webp` in the hero's left column below the
  headline and text, beside the form card (desktop); on mobile
  it drops below the form. The 4:5 text-free version
  `dc-worker.webp` is in this folder's root alongside it.
- **FAQ added:** the data-center FAQ (7 questions, same as
  Version A) is new on this page — it had none. White cards
  in this page's own palette (#ffffff cards, #c9bf94 borders,
  DM Sans questions), `id="coverage"`, closing with a
  "CHECK MY OVERTIME PAY" button, plus a "Questions Answered"
  link in the footer Quick Links. The two one-word "No"
  answers were written out from the page's own copy.
- **Header phone:** now "Call Us At: **713-425-6445**" with
  the number bold, exactly as on the wage and Version A pages.
- **Kept as-is:** the sample pay-stub figure (`.stub`) in the
  "What to Look for on Your Pay Stub" section — byte-identical
  to his live files — and the page's own colors and ideas
  (hi-vis sand, navy CTAs, pale-yellow bands, DM Sans, Caveat
  red-pen note, IBM Plex Mono stub table). The form card is
  untouched — the Dec 1–4 flex fix is in these files as
  verified live on the sibling pages.
- **Stylesheet is `css/style.css?v=3`** (fresh cache-buster;
  the live page currently links it with no version).

## Subject

Same claim as Versions A and B: data center workers' missing
overtime pay — bonuses, per diem, and shift pay that may need
counting in the overtime rate under federal law. Trades incl.
electricians, laborers, cable/fiber installers, pipefitters,
HVAC techs, carpenters, ironworkers, operators; union/nonunion,
direct/staffing agency; current or former.

## Framework carried over (unchanged)

- MTAA CIPA block script in the head
- Meta Pixel **249210042119489** + ViewContent (the client's
  pixel — the live page runs on it now, see the 2026-12-04 note)
- MTAA form embed **nf_24b83b6da4c142abbfbb38567eb56141** (formId 21)
  in the overflow form card (hangs past the hero; the card flexes
  with the form)
- Relative footer legal links (privacy-policy.html / disclaimer.html)

## Branding

- **Kennedy Law Firm, LLP**, 2925 Richmond Ave., Ste. 1200,
  Houston, TX 77098 — Galvin Kennedy responsible for the page
- Phone **713-425-6445** in the header and footer (the file
  displays it twice)
- Header carries the **KENNEDY-logo.webp** image (the live
  page uses the logo, not the text wordmark the Nov 30 build
  used) — drop the file into this folder's root
- Footer disclaimer is the file's own four paragraphs, verbatim
  (identical to Version A's)
- Verified: zero traces of the checklist build's content or the
  tobacco framework

## Palette — from the client's file

| Surface | Color |
|---|---|
| Page / hero / footer background | hi-vis sand `#fffbea` |
| Header / cards / stub | white `#ffffff` |
| Headings / ink | navy `#1b2a41` |
| CTA buttons | navy `#1d3f7a` (hover `#142d58`) |
| Section-heading + quiz-heading bands | pale yellow `#fff2bf` |
| Headline highlighter | yellow `#ffd166`-style gradient |
| Answer tiles (file's native form) | `#fff2bf`, border `#e9cd62` |
| Borders / rules | sand `#c9bf94` / `#efe3b4` |
| Red pen notes + OT-rate circle | red `#d62828` |
| Header / footer phone | navy `#1d3f7a` |
| Pre-headline | navy `#142d58` |

Type is **DM Sans** throughout (headings at 800), with
**Caveat** for the handwritten red-pen note and **IBM Plex
Mono** for the pay-stub table. Headings run smaller than the
framework's usual sizes to match the file: hero 46px, section
titles 28px, quiz heading 22px.

## Content — kept to what this version actually has

In the file's order:

1. Hero: pre-headline "Data Center Workers:", H1 "Worked on
   a Data Center Project? Got Extra Pay? Your Overtime Might
   Be Short." (second line highlighted), the subhead, the
   worker photo below the copy, and the form card beside it —
   "Check your overtime in 60 seconds" with the trust line
   "Free, confidential initial review by Kennedy Law Firm,
   LLP. No obligation to hire the firm."
2. "What to look for on your pay stub" — the lede, the example
   pay-stub figure (white card, tilted -1deg, mono table:
   regular 40 hrs @ $45.00, overtime 20 hrs @ $67.50 circled
   in red, daily bonus $600.00 highlighted yellow, per diem
   $840.00), the red handwritten "Was the bonus counted in the
   overtime rate?", and the caption "Example only. Not
   anyone's real pay records."
3. "Why this matters" — the federal-law lede plus the trades
   list (ending "Current or former.")
4. "Frequently Asked Questions" — seven Q&As as white cards
   (employer retaliation, pay stubs, who it covers, what
   extra pay counts, lawsuit enrollment, what happens after
   submitting, who reviews), closing with a "CHECK MY
   OVERTIME PAY" button (added 2026-12-04; this version had
   no FAQ before)

No qualify cards, no extra-pay cards, no "What happens
next", no closing CTA — this version has none, so neither does
this build.

The five-question quiz (worked on a data center project; how
paid — incl. day rate; more than 40 hours; extra pay; project
state — the 8-state list + another state) plus contact,
employer, and consent is the file's native one-question-at-a-
time stepper, replaced here by our MTAA embed, as on the other
Kennedy builds. Its Q1 is the file's Q1, which is also the
live checklist page's Q1.

## CSS changes vs the checklist build

Colors and heading/body font-family values (DM Sans throughout),
plus the sample's components the framework has no rule for
(grouped in the marked block at the end of style.css): the pay
stub figure with its red-pen notes and the caption. Two small
deliberate departures from a pure color swap, both driven by
the file: the pre-headline is styled like the file's (20px
bold navy, not the framework's small-caps eyebrow), and the
heading sizes are scaled down to the file's (hero 46px,
section titles 28px, quiz heading 22px). The hero renders flat
sand — this version has no hero photo, so the parallax class
is off the hero and its rule points at the usual placeholder.
The checklist card rules from the previous build were removed.
Diff-verified; all CSS variables used are defined in `:root`.

## Placeholders

- **`KENNEDY-logo.webp`** — the firm's logo, referenced in
  the header and footer. Drop it into this folder's root.

The hero figure photo is filled (2026-12-04): the wide 16:9
crop `dc-worker-wide.webp` (a text-free version of the
"Bonus Left Out" ad) sits in the hero's left column below
the copy on desktop and below the form on mobile. The 4:5
text-free version is `dc-worker.webp` in this folder's root.
The parallax bands point at `YOUR-IMAGE-URL-HERE` (unused on
this page's sections, kept from the framework).

## Flags

- **This version is live now** at overtimejusticehelp.com/quiz/
  (confirmed 2026-12-04) — the Nov 30 build came from the file
  alone, but the Dec 4 build is from his current live files.
- **Tracking:** the client's file carried no Meta Pixel, but
  the live page runs on the client's pixel (249210042119489)
  — carried over as uploaded, like Versions A and B. The CIPA
  block is in place as usual.
- **The file's native form has an empty lead endpoint**, same
  as the other Kennedy versions (`leadEndpoint: ""`). This
  build uses our MTAA embed instead, so leads flow normally.
- **The file has no legal links** — its Privacy Policy link is
  a `#privacy-policy` placeholder the file itself flags as "not
  set". The framework's relative privacy-policy.html /
  disclaimer.html links are kept (his own pages).
- **No fee language.** The file says nothing about fees or
  contingency, so none is claimed on this page.
- **The existing overtime.js form config already covers this
  version's questions** — same five questions (worked on a
  data center project; how paid incl. day rate; over 40 hours;
  extra pay; state), verified against the config, which
  includes "Day rate". No new config was needed, and the live-A
  Q1 variant question from Nov 24 is untouched by this build.
