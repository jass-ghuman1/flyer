# Web accessibility — release standard

**Engineering target:** [WCAG 2.2 Level AA](https://www.w3.org/TR/WCAG22/). This is a portfolio-wide target, not a certification or an assertion that the applicable law is identical in every province. Check the organization's jurisdiction, size, industry, obligations, and any exceptions with its legal/compliance lead.

Canadian references:
- [Accessible Canada Act scope](https://accessible.canada.ca/about-us): federal jurisdiction.
- [Ontario website accessibility guidance](https://www.ontario.ca/page/how-make-websites-accessible): AODA requirements for covered organizations.
- [Manitoba Accessible Information and Communication Standard](https://web2.gov.mb.ca/laws/regs/current/047-2022.php): applicable WCAG 2.1 AA web content and applications, subject to the regulation.

## Release gate (new pages and updates)

- [ ] Run the actual production build and test every representative page/template and each complete user journey with browser-based axe-core or equivalent; fix applicable violations, including generated output.
- [ ] Complete keyboard-only navigation (Tab/Shift+Tab, Enter, Space, Escape, arrows where appropriate): logical order, visible unobscured focus, skip links where repeated navigation exists; no keyboard traps.
- [ ] Verify screen-reader navigation, headings, landmarks, meaningful link/button names, form labels, instructions and announcements, errors, modal focus and return. Test with NVDA/Firefox or equivalent and VoiceOver/Safari.
- [ ] Measure rendered contrast (4.5:1 ordinary text, 3:1 qualifying large text and required non-text UI contrast), without relying on colour alone.
- [ ] Test responsive reflow at 320 CSS pixels / 400% zoom, 200% text scaling, text spacing, touch targets and orientation. Ensure zoom is not disabled.
- [ ] Verify image descriptions and decorative alternatives, captions/transcripts and audio descriptions where applicable, accessible downloadable PDFs, and alternative ways to obtain third-party content or complete transactions.
- [ ] Test reduced motion, any timed experiences, interactive controls, mobile menus, consent/age gates, and dynamic content including error/empty/loading states.
- [ ] Verify links for accessibility feedback and how an accessible format or accommodation can be requested. Confirm the organization has an actual process to receive and address requests before making any public claim.
- [ ] Retest after deploying, record evidence (date, route, browser/assistive technology, criterion, result, owner), and resolve remaining issues before asserting conformance.

Automated scans and source changes alone cannot establish WCAG conformance. Do not add a badge or claim legal compliance until a complete evaluation of the actual published content and functional journeys succeeds. Review after every release.

