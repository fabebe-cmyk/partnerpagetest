# i3 integrator landing page (prototype, Nov 27 2026)

Landing page for security, POS, network and managed service integrators, built from the
Nov 26 meeting: "Why should an integrator look at AI?", a commercial or retail split,
an AI readiness survey that sends the lead to Andrew in HubSpot, and the security
assessment as a tool integrators can use with their own customers. Look and feel follows
the FMI APGR page (i3 brand kit rev. 20260214).

## Files

| File | What it is |
|---|---|
| `index.html` | The landing page: inline CSS and JS, plus GSAP 3.13 (with ScrollTrigger) and anime.js v4 from CDNs. Nine sections: hero and trust strip, problem, revenue calculator, how it works, retail and commercial, assessment, research, FAQ, final CTA. Everything still works if the CDNs fail, and visitors who ask for reduced motion get the static page. |
| `survey.html` | All four surveys in one page, picked with `?s=` (below). |
| `brief.html` | The gated lead magnet: i3's integrator trend brief, written from SIA and Bloomberg sources. |
| `assets/` | Logos, the rotating camera clip (from APGR), and the two assessment workbooks. |

### The four surveys

| URL | Survey | Data |
|---|---|---|
| `survey.html?s=ai-retail` | AI readiness check, retail integrators (13 questions, scored out of 30) | Sent to HubSpot |
| `survey.html?s=ai-commercial` | AI readiness check, commercial integrators (13 questions, scored out of 30) | Sent to HubSpot |
| `survey.html?s=security-quick` | Security self-assessment, **Option A**: 10 questions | Stays in the browser |
| `survey.html?s=security-full` | Security self-assessment, **Option B**: 20 questions in two optional modules | Stays in the browser |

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

## Before launch

1. **HubSpot forms (not created yet; needs your OK).** Create two forms in portal 43523281
   and paste their GUIDs into the `CONFIG` blocks:
   - *AI readiness form* (`survey.html`, `CONFIG.hubspot.formGuid`): firstname, email, company,
     phone, plus the custom contact properties below.
   - *Trend brief form* (`index.html`, `CONFIG.hubspot.briefFormGuid`): firstname, email,
     company, i3_integrator_segment.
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
3. **Workflow for Andrew.** On readiness-form submission: make sure Andrew owns the contact,
   create a call task due 9 am the next business day, and send the "Andrew will call you in
   the morning" email. The results screen already promises this, so the workflow must exist
   before launch. Check whether Form Workflow 1795956151 (task to contact owner) covers part of it.
4. **Tag manager.** Set `CONFIG.gtmId` (for example GTM-TVHPVRK) on both pages. Events pushed:
   `click_to_call`, `readiness_click`, `path_select`, `readiness_start`, `readiness_submit`,
   `brief_submit`. The security checks never load GTM, on purpose.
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
