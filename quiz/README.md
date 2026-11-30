# Overtime Justice Help — Quiz-First Variant (Version C)

Static GitHub Pages rebuild of the client's supplied file
(`Option_C_-_Quiz_First.html`), converted into our current
framework format. A third data-center overtime variation —
"quiz first": the quiz sits at the top of the page, with a pay
stub explainer underneath. Built from the overtime checklist
build (`github-overtime-justice-help-checklist-landing-page/`).
HTML + CSS only, no PHP.

## Subject

Same claim as Versions A and B: data center workers' missing
overtime pay — bonuses, per diem, and shift pay that may need
counting in the overtime rate under federal law. Trades incl.
electricians, laborers, cable/fiber installers, pipefitters,
HVAC techs, carpenters, ironworkers, operators; union/nonunion,
direct/staffing agency; current or former.

## Framework carried over (unchanged)

- MTAA CIPA block script in the head
- Meta Pixel **1238664640565416** + ViewContent
- MTAA form embed **nf_3270a8a1b0e4425cb70e9f97f2fa5a3c** in the
  overflow form card (hangs past the hero, scrolls internally)
- Relative footer legal links (privacy-policy.html / disclaimer.html)

## Branding

- **Kennedy Law Firm, LLP**, 2925 Richmond Ave., Ste. 1200,
  Houston, TX 77098 — Galvin Kennedy responsible for the page
- Phone **713-425-6445** in the header and footer (the file
  displays it twice)
- Header carries the firm name as **text** — there is no logo
  image in this version, so none is referenced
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
   Be Short." (second line highlighted), the subhead, and the
   form card beside it — "Check your overtime in 60 seconds"
   with the trust line "Free, confidential initial review by
   Kennedy Law Firm, LLP. No obligation to hire the firm."
2. "What to look for on your pay stub" — the lede, the example
   pay-stub figure (white card, tilted -1deg, mono table:
   regular 40 hrs @ $45.00, overtime 20 hrs @ $67.50 circled
   in red, daily bonus $600.00 highlighted yellow, per diem
   $840.00), the red handwritten "Was the bonus counted in the
   overtime rate?", and the caption "Example only. Not
   anyone's real pay records."
3. "Why this matters" — the federal-law lede plus the trades
   list (ending "Current or former.")

No FAQ, no qualify cards, no extra-pay cards, no "What happens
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

None. This version has no logo image and no hero photo — the
firm name is text and the hero is flat sand. The parallax
bands point at `YOUR-IMAGE-URL-HERE` (unused on this page's
sections, kept from the framework).

## Flags

- **This version is not live anywhere I could find.** No URL
  was supplied with the file, and the live overtimejusticehelp.com
  pages show Versions A and B — so this build comes from the
  file alone, with no live rendering to cross-check against.
- **The file carries no tracking at all** — no Meta Pixel, no
  CIPA block. This build adds our framework pixel and CIPA as
  usual. (Versions A and B each carried the client's pixel
  249210042119489; this one carries none, so there is no
  client pixel to swap to.)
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
