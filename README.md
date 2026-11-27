# i3 integrator landing page (prototype, Nov 27 2026)

Landing page for security, POS, network and managed service integrators, built from the
Nov 26 meeting: "Why should an integrator look at AI?", a commercial or retail split,
an AI readiness survey that sends the lead to Andrew in HubSpot, and the security
assessment as a tool integrators can use with their own customers. Look and feel follows
the FMI APGR page (i3 brand kit rev. 20260214).

## Files

| File | What it is |
|---|---|
| `index.html` | The landing page: inline CSS and JS, plus GSAP 3.13 (with ScrollTrigger) and anime.js v4 from CDNs. Sections: hero (readiness check: retail, commercial or both, plus "talk to the channel team"), customer logo band, problem, revenue calculator with partner profitability, retail/commercial/both, Why i3 (differentiators, winning new business, growing accounts, partner support, ease of doing business), customer stories, security assessment, FAQ, and a four-field contact form that needs no assessment. Everything still works if the CDNs fail, and visitors who ask for reduced motion get the static page. |
| `survey.html` | The adaptive AI readiness check and the two security checks in one page, picked with `?s=` (below). |
| `brief.html` | The gated lead magnet: i3's integrator trend brief, written from SIA and Bloomberg sources. |
| `assets/` | Logos, the 18 customer logos from the i3 homepage carousel (`assets/logos/customers/`), the rotating camera clip (from APGR), and the two assessment workbooks. |

### The surveys

| URL | Survey | Data |
|---|---|---|
| `survey.html?s=ai` | AI readiness check, adaptive. The first question asks retail, commercial or both; the rest is built from the answer (14 or 15 questions, scored out of 30) | Sent to HubSpot |
| `survey.html?s=ai&seg=retail` (or `commercial`, `both`) | Same check with the first question already answered (13, 13 or 14 questions). The landing page does not use these: every button there goes to the plain check, which asks the question itself. Keep them for ads or emails aimed at one segment. The old `?s=ai-retail` and `?s=ai-commercial` links still work. | Sent to HubSpot |
| `survey.html?s=security-quick` | Security self-assessment, **Option A**: 10 questions | Stays in the browser |
| `survey.html?s=security-full` | Security self-assessment, **Option B**: 20 questions in two optional modules | Stays in the browser |

### How the adaptive readiness check works (channel team request)

The channel team asked for one check that covers integrators who sell to both retail and
commercial customers. There is no intro screen: the landing page button opens the check on
"Who do you sell to?", and the answer decides
what comes next:

| Answer | Customer list | Extra question | Customer opportunity questions (scored) |
|---|---|---|---|
| Retail | Grocery, c-store and fuel, QSR, specialty retail, thrift | none | POS systems; shrink and refund abuse requests |
| Commercial | Manufacturing, warehousing and distribution, K-12, other commercial | none | Workplace safety requests; multi-site customers |
| Both | All nine | How the work splits (mostly retail, about even, mostly commercial), unscored | One retail (shrink) and one commercial (safety) question |

Every path has the same ten scored questions in five areas, so every result is out of 30
and comparable. If the visitor goes back and changes their answer, the customer list and
the opportunity questions reset. Results, the suggested i3 products and the HubSpot
`i3_integrator_segment` value (Retail, Commercial or Both) follow the answer. The work
split for "Both" goes into `i3_ai_readiness_answers`, so no new property is needed for it.

**Option A or Option B, for your boss to pick.** Both use the question bank, answer scale,
risks and recommendations from his three documents.
- **A (quick check):** 10 questions, about 4 minutes. Seven physical security and safety
  questions plus three cybersecurity questions, so roughly a third is cyber and privacy, as
  he asked in the meeting. P01, P03, P04, P05, P07, P09, P10, C02, C03, C04.
- **B (full):** all 20 questions as two modules (physical security and safety;
  cybersecurity and privacy). The user takes one or both. This is exactly the structure the
  `i3_Business_Security_Survey.docx` brief describes.

### Decision needed: the security survey brief conflicts with the meeting

The meeting plan was "connect the survey to HubSpot and give them a mark." The
`i3_Business_Security_Survey.docx` brief says the opposite, and the build follows the brief:

- browser-only processing: no transmission, storage, tracking or CRM link for answers
- a private summary of counts by response and area, **no percentage score**
- downloads without requiring contact details
- any contact form kept separate from the answers

So the security checks send nothing and load no tag manager, analytics or session replay
(verified: zero third-party requests). The **AI readiness checks** are the lead capture:
they ask about the integrator's business, not a site's vulnerabilities, so they collect
contact details and go to HubSpot. If your boss wants security answers in HubSpot after
all, that needs his sign-off plus privacy and legal review, because his own brief rules it out.

## Nov 27 partner rework (boss's notes)

The boss asked for the page to explain why integrators should choose i3, not only why they
should sell AI. Each note and where it is answered:

| Note | Where on the page |
|---|---|
| Why work with i3? | **Why i3** (`#partner`): six differentiators (35+ years, in-house patented AI, hardware agnostic, one platform, SOC 2 Type 2, selective network) |
| Business growth | **Why i3**: "Win new business" and "Grow existing accounts" cards |
| Partner profitability | **Revenue** (`#revenue`): the calculator plus "Make money beyond hardware and installation" |
| Partner support | **Why i3**: "Partner support" card with sales, technical, training and business development |
| Customer success | Logo band under the hero, plus **Customers** (`#customers`): three results and three quotes |
| Ease of doing business | **Why i3**: "Easy to work with" card, and the three getting-started steps in `#contact` |
| Partner engagement without an assessment | "Talk to us" in the nav, "Talk to the channel team" in the hero, Why i3 and FAQ, and the four-field form in `#contact` (demo, partner, call or trend brief) |

To keep the length in check, the research band (SIA and Bloomberg numbers) moved into the
trend brief, which is offered in the contact form, and two FAQs that repeated page content
were cut. Desktop height went from about 9,400 px to about 10,750 px; mobile from about
14,900 px to about 18,250 px.

### Where the new claims come from (all checked on i3international.com, Nov 27 2026)

- **Partner program:** i3international.com/partners/ and the Why_Partner_With_i3.pdf brochure:
  annual recurring revenue model; co-branded marketing and certifications; dedicated sales
  support; semi- or fully funded POCs; partner portal with sales tools, documentation and
  demo kits; webinars, events and workshops; cross-selling and upselling through cloud
  analytics and AI; Solution Integrator and Integrated Technology partner types.
- **Support:** support.i3international.com/contact-us: technical support 1.877.877.7241,
  Monday to Friday 8 AM to 8 PM ET, after-hours callback; online downloads, documentation
  and training. i3 Concierge Services page: remote configuration, CMS health monitoring,
  end-user training, daily server and camera monitoring, quarterly monitoring report,
  dedicated project manager.
- **Differentiators:** About page (family-run, 35+ years, hardware agnostic, in-house
  patented AI, SOC 2 Type 2); footer (Toronto head office, Kennesaw GA office); homepage
  (single locations to multi-site enterprises). Brochure: i3Host single sign-on.
- **Customer logos:** the 18 logos in the i3 homepage carousel, downloaded as-is. No hardware
  store logos are in that set.
- **Customer stories:** regional c-store (June 2026, 3 to 45 stores, $33,500, cases built
  with i3's AP analysts, who support larger accounts only); Goodwill of Central & Southern
  Indiana (2021, low 70s to high 90s accuracy, integration partner ERC); The Kent Companies
  (2020, one-site trial to 14 more Avis Lube stores and 75 other locations); quotes from
  Fred Brewster (ZIPS), Rochelle Schamehorn (Mission Thrift) and Corey Freeman (Cosentino's).
  All within the 10-year window and printed without dates.
- **Not used:** the ASC integrator story with the City of El Paso has strong integrator
  quotes about i3 support, but it is from 2015, outside the 10-year window. The XYZ Grocer
  and Cosentino's 27-store stories are i3Ai Sentry (facial matching) results.
- **Caution:** customer logos and names are fine on this page because i3 already publishes
  them on its own site, but marketing has no permission to use them in **paid ad creative**.
  If this page becomes an ad destination, keep the logos on the page and out of the ads.

## Before launch

1. **HubSpot forms (not created yet; needs your OK).** Create two forms in portal 43523281
   and paste their GUIDs into the `CONFIG` blocks:
   - *AI readiness form* (`survey.html`, `CONFIG.hubspot.formGuid`): firstname, email, company,
     phone, plus the custom contact properties below.
   - *Channel contact form* (`index.html`, `CONFIG.hubspot.contactFormGuid`): firstname, email,
     company, i3_channel_request. It replaces the old trend brief form: picking "Get the
     integrator trend brief" unlocks the brief, and the other three choices go to the channel team.
   Both submit with the Forms API v3 and pass the `hubspotutk` cookie when present.
   With an empty GUID the pages run in prototype mode and say so on screen.
2. **Custom contact properties** used by the readiness form:
   `i3_integrator_segment` (Commercial, Retail, Both), `i3_customer_verticals` (multiple
   checkboxes: Grocery; Convenience and fuel; Quick service restaurants; Specialty retail;
   Thrift; Manufacturing; Warehousing and distribution; K-12 education; Other commercial),
   `i3_customer_sites` (1 to 25; 26 to 100; 101 to 500; More than 500), `i3_integrator_role`
   (Owner or CEO; Sales leader; Product or technical leader; Account manager or salesperson;
   Other), `i3_ai_readiness_score` (number, 0 to 30), `i3_ai_readiness_level` (Getting
   started; Building momentum; Ready to lead), `i3_ai_readiness_answers` (multi-line text).
   The contact form needs one more: `i3_channel_request` (Talk to the channel team; Request a
   demo; Become an i3 partner; Get the integrator trend brief).
3. **Workflow for Andrew.** On readiness-form submission: make sure Andrew owns the contact,
   create a call task due 9 am the next business day, and send the "Andrew will call you in
   the morning" email. The results screen already promises this, so the workflow must exist
   before launch. Check whether Form Workflow 1795956151 (task to contact owner) covers part of it.
   The contact form also needs routing: demo and partner requests to Andrew. Its thank-you
   message says only that the channel team "will be in touch", so add a timing promise once
   the workflow exists.
4. **Tag manager.** Set `CONFIG.gtmId` (for example GTM-TVHPVRK) on both pages. Events pushed:
   `click_to_call`, `readiness_click`, `contact_click`, `path_select`, `calculator_use`,
   `contact_submit`, `readiness_start` (fires when the check opens, since there is no intro
   screen), `readiness_segment` (the first answer), `readiness_submit`. The security
   checks never load GTM, on purpose.
5. **Canonical URL.** `index.html` uses `https://www.i3international.com/integrators/` as a placeholder.
6. **Videos.** The two video slots in "Two ways in" are placeholders for the integrator and
   end-user interviews. The FMI interview clips in the APGR repo are grocery and APGR-specific
   and don't fit this audience.
7. **Workbooks.** Both `.docx` files are marked "Draft for publication review". Per the
   brief, content, security, privacy and legal owners approve them before release. The
   `i3_Business_Security_Survey.docx` file itself is internal (it has team instructions) and
   is not published.
8. **Hosting.** Static files, no build step. Works on GitHub Pages or any static host, or
   paste the pages into the i3 site (marketing edits front end only; ARD owns the back end).

## Claims and sources

- i3 product names and scope come from `skills/i3-landing-page-builder/references/i3-solutions.md`.
  Smart-ER is described only as POS exception detection paired with synchronized video.
- Checked on i3international.com on Nov 27 2026: phone 1.866.840.0004, "over 35 years of
  experience", "family-run business" (partners page), privacy and terms URLs, Partner
  Program URLs. The homepage hero now reads "Integrated AI Video Solutions"; the
  skill's tagline ("Affordable, Integrated AI Solutions.") is no longer on the homepage,
  so the page uses no tagline.
- No customer logos, testimonials or i3 performance numbers are used. Market numbers on
  the page and in the brief come from SIA and Bloomberg pages, cited in the footnotes.
- Research checked Nov 27 2026. securityindustry.org blocks automated fetches, so SIA pages
  and PDFs were read from Wayback Machine snapshots. bloomberg.com returned 403: the
  Bloomberg Intelligence $2.3T forecast is confirmed only through a secondary report of the
  press release, so open that page in a browser before launch. Everything else was read on
  the source page or Bloomberg's free PDFs. All findings are paraphrased.
- SIA's current Megatrends report is the **2026 edition (10 trends, Dec 2025)**, not 12.
  The 2027 edition is expected in mid-December 2026; update the trend list and the brief then.
- The brief also cites three non-SIA, non-Bloomberg sources, labelled as such: SIA's
  Sept to Oct 2026 index as reported by SecurityInfoWatch, Omdia via ICT Business, and
  Security Sales &amp; Integration's 2023 recurring revenue survey.

## Run locally

```bash
python -m http.server 8095 --directory i3-integrator-landing
```

Open http://localhost:8095/ (the `integrator-lp` preview in `.claude/launch.json` does the same).
