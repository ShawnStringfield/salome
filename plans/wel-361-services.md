# WEL-361 — Development services page

Build a reviewable /services page for employers/recruiters and prospective clients.
Keep the existing home-page copy and The Setup unchanged; add one services link.

## Scope
- Use the current dark editorial palette and Playfair/Inter typography.
- Cover React/TypeScript development, AI automation, and review/repair of AI-built apps.
- Add resume-backed selected-work summaries with stable anchors for WEL-362 case studies.
- Use the existing hello@wellrooted.io address with distinct employer/client subjects.
- Add canonical/social metadata and sitemap entry.

## Sources and boundaries
- Newer IQVIA DOCX resume is authoritative; older Technical Lead PDF corroborates UI experience.
- CVS engagement ended December 2026. No private contact details, location, rates, resume download, or unverified outcomes.
- WEL-353 Author copy is available at `WellRooted/Marketing/Market Ready/services-page.md`.
- Use Author's public prose for the hero, services and contact sections. Retain the site's
  `hello@wellrooted.io` contact address as WEL-361 requires; the draft's resume email is not used.
- Lay out the longer service copy as readable stacked sections. Preserve selected-work
  summaries until WEL-355 delivers the full case studies for WEL-362.
- Draft PR and non-production Netlify preview only. Shawn approves before merge.

## Verification
Build Astro, inspect generated metadata/links/content and preservation of home-page copy,
check Comet at phone and desktop widths, and verify preview responses. Record evidence in Linear.
