# i3 integrator landing page: 2027 growth redesign (Nov 28 2026)

This is the landing page for security, POS, network and managed service integrators. It was rebuilt
from Andrew's brief, *Integrator landing page: 2027 growth strategy* (call with Andrew Ezechiels,
Nov 27 2026). The page now sells business growth, not products. Its first action is the AI
readiness assessment; talking to the partner team comes second.

Look and feel follow the i3 brand kit (rev. 20260214).

## Files

| File | What it is |
|---|---|
| `index.html` | The landing page: inline CSS and JS, plus GSAP 3.13 (with ScrollTrigger) and anime.js v4 from CDNs for motion. |
| `survey.html` | The AI readiness assessment and the two security self-assessments, chosen with `?s=` (see below). |
| `brief.html` | The gated lead magnet: i3's integrator trend brief (SIA and Bloomberg sources). |
| `assets/` | Logos, the 18 customer logos from the i3 homepage carousel, the hero camera clip, and the two assessment workbooks. |

## Page sequence (brief section 04)

| # | Section | Anchor | Notes |
|---|---|---|---|
| 1 | Hero + AI readiness assessment | `#top` | "Is Your Business AI Ready for 2027?" plus the dominant "Discover Your AI Readiness Score" button. "Speak with our partner team" is secondary. The hero clip carries five illustrative alerts, one per industry. |
| 2 | Recurring revenue calculator | `#revenue` | Sites × adoption rate × monthly revenue × 12 = annual **gross** recurring revenue, in USD. Defaults: 50 × 100% × $40 → $24,000 a year, $72,000 over three years. The formula is shown under the result. |
| 3 | Business growth + Vision | `#growth` | A one-line "price decides" lead-in (the old problem section, shortened), then four benefit cards. Each card separates **Available now** from **In development** (Vision). |
| 4 | Industries | `#industries` | Five tabs, in this order: Retail (open by default), Education, Industrial, Banking, Commercial. Each tab has its own applications, i3 solutions, approved logos and a readiness button that pre-ticks that industry. |
| 5 | Integrator videos | `#integrators` | A gallery of four cards. These are "Interview coming soon" placeholders until the footage arrives (see Videos). |
| 6 | End user videos + verified results | `#results` | A second four-card gallery, then the three published customer results and three quotes, merged here from the old Customers section. |
| 7 | Why partner with i3 | `#partner` | Technology, People and Support. |
| 8 | Secondary resources + FAQ | `#resources` | The security self-assessment (quick and full), both workbooks, the partner brochure, the trend brief, and a five-question FAQ accordion. |
| 9 | Final assessment + consultation | `#contact` | The readiness button again, plus a four-field "Speak with our partner team" form that needs no assessment. |

Other changes from the brief:
- **Navigation:** four links (Revenue, Industries, Partners, Resources), the phone number, and the readiness button.
- **Mobile:** on phones, a sticky readiness bar sits at the bottom of the screen. It hides while the hero or final button is visible, so it never covers either one.
- **Typography:** body text is 19px on desktop and 17px on mobile, with headings and white space increased. Copy is cut to two or three sentences per section. Only legal fine print is under 16px.
- **Motion (restored Nov 28):** GSAP 3.13 with ScrollTrigger, and anime.js v4, from CDNs. They drive:
  - the hero: word-by-word headline intro, drifting background blobs, camera scan line, viewfinder draw, live clock, pointer parallax, and a rotating alert feed covering all five industries
  - the rest of the page: staggered scroll reveals, count-ups (77%, ~40%, 45, 89), the calculator figure, industry-tab card transitions and story arrows

  The page still works if the CDNs fail. Visitors who ask for reduced motion get the static page.
- **Removed:** the scrolling logo band (logos now sit in the industry tabs as static grids, so no pause control is needed), the quote-card animation, the "three steps" list, and the SIA Megatrends callout. The SIA 77% stat stays in the growth lead-in, and the SSI ~40% stat stays next to the calculator.

### Logos by industry

| Tab | Logos |
|---|---|
| Retail, grocery and restaurants | Goodwill, Kroger, Whole Foods, ShopRite, Weis, Cosentino's, Vallarta, Five Below, Parkland, Minit Mart, Burger King, Popeyes, Wendy's, Tim Hortons, Bojangles |
| Schools and education | York Region District School Board |
| Industrial and logistics | Cascades |
| Commercial and corporate | none yet, so the row is hidden |
| Banking and financial services | none yet, so the row is hidden |

The YMCA logo is **left out** until its segment is confirmed. To add logos, put the file in
`assets/logos/customers/` and add it to `LOGOS` in the `index.html` script. The row appears by
itself once the list isn't empty.

### Videos

Both galleries are built from `VIDEOS` in the `index.html` script. Each card shows an "Interview
coming soon" placeholder until you give it a `src`:

```js
{ title:'Why they partner with i3', desc:'…', src:'assets/video/integrator-1.mp4',
  poster:'assets/video/integrator-1.jpg', captions:'assets/video/integrator-1.vtt',
  who:'Name, Company', length:'1:45' }
```

Captions (`.vtt`) are expected for every video. Use only approved footage, and never publish a
placeholder testimonial as real customer evidence. **Before launch, swap or remove every "coming
soon" card.**

## The AI readiness assessment (`survey.html?s=ai`)

It follows brief section 10: eight questions, about 3 minutes, opening straight on question 1.

| # | Question | Scored? |
|---|---|---|
| 1 | Which industries do you serve? (multi: the five industries + Other) | no |
| 2 | Are you actively selling AI solutions? | **AI solution adoption** (20%) |
| 3 | What proportion of your revenue is recurring? | **Recurring revenue strategy** (20%) |
| 4 | How consistently do you generate qualified leads? | **Lead generation capability** (20%) |
| 5 | How prepared is your sales team to sell AI? | **Sales knowledge and training** (20%) |
| 6 | How prepared is your technical team to deploy and support AI? | **Technical and service readiness** (20%) |
| 7 | What is your biggest barrier to growth? | no |
| 8 | Which areas of i3 support would be most valuable? (multi) | no |

**Scoring:**
- Each scored question uses the same 0 to 4 maturity scale.
- Each category is normalized to 100 (answer ÷ 4 × 100), and the overall score is the average of the categories answered.
- Every question can be skipped. Skipped categories are left out of the average, not counted as zero, and the results say how many of the five categories were answered. If all five are skipped, the assessment asks for at least one answer.

Levels are 0–39 *Getting started*, 40–69 *Building momentum* and 70–100 *Ready to lead*.

**Results:** the score out of 100, the five category bars, and two or three recommendations. The recommendations target the weakest categories (under 75), plus the category matching the stated barrier. Each one points to i3 support that exists today; Vision items are tagged *In development*. Visitors can print their results, change their answers (the contact form isn't shown again, and the updated scores are resubmitted) or start over.

**Pre-ticked industry:** `survey.html?s=ai&ind=commercial|banking|retail|education|industrial`
pre-ticks question 1, and the industry tabs use these links. Old `?s=ai-retail`,
`?s=ai-commercial` and `&seg=` links still work.

**Campaign attribution:** any `utm_*`, `src` or `qr` parameters on the landing page URL are
copied onto every assessment link. They reach HubSpot through the form's `pageUri`, so a QR
code like `…/index.html?utm_source=qr&utm_campaign=isc-2027` is attributed.

### Decision for Andrew: contact details before results

Per the Nov 28 decision, the assessment **asks for contact details (name, work email, company,
optional phone) before showing the score**. This conflicts with two lines in Andrew's brief:
"provide basic results without requiring contact information" and the checklist item "basic
results require no contact details".

A middle option, if he wants it: show the overall score with no form, and unlock the category
scores and recommendations after the form. That's a small change in `advance()` and
`renderReadinessResults()`.

The contact step has an **optional** "personalized growth plan from Andrew" checkbox. Visitors
who don't tick it can still request the plan from the results screen.

## The security self-assessments

| URL | Survey | Data |
|---|---|---|
| `survey.html?s=security-quick` | Option A: 10 questions | Stays in the browser |
| `survey.html?s=security-full` | Option B: 20 questions in two modules | Stays in the browser |

These are unchanged except for larger text. As the `i3_Business_Security_Survey.docx` brief requires:
- answers never leave the browser
- no tag manager loads
- there's no percentage score
- answers are never mixed with the AI readiness assessment

Andrew's 2027 brief repeats this: "do not transfer private security assessment answers into HubSpot".

## HubSpot spec (sandbox first; nothing is connected yet)

Both forms run in **prototype mode** until a form GUID is set, so nothing is sent anywhere. Per
the brief, Ray and Hing should test everything in a HubSpot sandbox before any production portal
is connected.

1. **AI readiness form** (`survey.html`, `CONFIG.hubspot.formGuid`). Standard fields: `firstname`,
   `email`, `company`, `phone`. Custom contact properties:

   | Property | Type | Values |
   |---|---|---|
   | `i3_integrator_industries` | multiple checkboxes | Commercial and corporate; Banking and financial services; Retail, grocery and restaurants; Schools and education; Industrial and logistics; Other |
   | `i3_ai_readiness_score` | number | 0–100 (replaces the old 0–30 score) |
   | `i3_ai_readiness_level` | dropdown | Getting started; Building momentum; Ready to lead |
   | `i3_score_ai_adoption` | number | 0–100, blank if skipped |
   | `i3_score_recurring_revenue` | number | 0–100, blank if skipped |
   | `i3_score_lead_generation` | number | 0–100, blank if skipped |
   | `i3_score_sales_readiness` | number | 0–100, blank if skipped |
   | `i3_score_technical_readiness` | number | 0–100, blank if skipped |
   | `i3_growth_barrier` | dropdown | Finding qualified leads; Sales team knowledge of AI; Technical skills and staffing; Building recurring revenue; Customer budgets; Time and resources; Something else |
   | `i3_support_interests` | multiple checkboxes | Lead generation and campaigns; Sales training and coaching; Demonstrations and proofs of concept; Technical training; Recurring revenue packaging; Co-branded marketing |
   | `i3_growth_plan_request` | dropdown | Yes; No |
   | `i3_ai_readiness_answers` | multi-line text | every question and answer, for Andrew's call |

   The old `i3_integrator_segment`, `i3_customer_verticals`, `i3_customer_sites` and
   `i3_integrator_role` properties are no longer sent.
2. **Partner team form** (`index.html`, `CONFIG.hubspot.contactFormGuid`): `firstname`,
   `email`, `company` and `i3_channel_request`. The request values are now: Talk to the partner
   team; Request a demo; Become an i3 partner; Get the integrator trend brief.
3. **Workflow (Ray, sandbox):** dedupe on email. Capture the industries and campaign source.
   When `i3_growth_plan_request` = Yes or the request is a demo or partnership, assign the contact to
   Andrew and create a follow-up task. Results and thank-you screens promise no timing, so add one
   only once the workflow exists. Per the brief, send no automatic outreach without approved
   consent and suppression rules. If legal wants a marketing opt-in, add `legalConsentOptions`
   to the Forms API calls.
4. **Spam:** both forms have a hidden honeypot field. Add HubSpot's own spam protection or a
   server-side check before launch.
5. **Tag manager:** `CONFIG.gtmId` is empty on both pages, and nothing loads until it's set and
   approved. These events are pushed to `dataLayer`:
   - `readiness_click`, with the placement (hero, nav, sticky, industry tab and so on)
   - `contact_click`, `click_to_call`, `calculator_use`, `industry_select`, `video_play`, `contact_submit`
   - `readiness_start`, `readiness_submit`, `growth_plan_request`

## Before launch (open decisions from the brief)

- [ ] Andrew: contact gate before results, or the teaser middle option (see above).
- [ ] Elsa: about 4 integrator and 4 end-user interviews, with thumbnails, captions and permissions. Swap out every "coming soon" card.
- [ ] Approved logos for **commercial** and **banking**; confirm which segment the **YMCA** logo belongs to.
- [ ] Andrew, Ray and Hing: validate Vision before any wording changes from "In development".
- [ ] Andrew: approve the five assessment questions, the answer scales and the level thresholds. Pilot with a few integrators to confirm the 3-minute claim.
- [ ] Calculator currency (USD) and assumptions.
- [ ] Ray and Hing: HubSpot sandbox tests for deduplication, attribution and task assignment.
- [ ] Privacy notice, consent and spam review.
- [ ] Final production URL (`index.html` uses `https://www.i3international.com/integrators/` as a placeholder canonical).
- [ ] Workbooks: both `.docx` files are marked "Draft for publication review" and need content, security, privacy and legal sign-off.
- [ ] Accessibility pass with a screen reader, plus a Lighthouse run on the production host.

## Claims and sources

- **Partner program, support and differentiators:** checked on i3international.com on Nov 27 2026.
  - partners page and the Why_Partner_With_i3.pdf brochure
  - support.i3international.com contact page
  - Concierge Services page
  - About page
- **Customer results and quotes:** i3's published success stories (c-store 3 → 45, Goodwill with ERC, The Kent Companies), all within the 10-year window and printed without dates. Customer logos and names are fine on the page because i3 already publishes them, but marketing has no permission to use them in **paid ad creative**.
- **Market numbers:**
  - SIA Security Market Index, May to June 2026 (77% negative impact)
  - Security Sales & Integration's 2023 recurring revenue survey (~40% recurring)
- **Vision:** described only as "in development". No features are promised as available, and no Vision internals appear on the page.
- **Banking tab:** lists the brief's illustrative applications and existing i3 products (Loitering Detection, Alarms & Search, CMS and Alert Center). It doesn't claim banking customers or bank-specific products.
- **Hero alerts:** illustrations, labelled as such.

## Run locally

```bash
python -m http.server 8095
```

Run that from this folder, then open http://localhost:8095/.
