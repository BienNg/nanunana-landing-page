# GEO Audit Report: NaNu NaNa – Du Học Đức

**Audit date:** 2026-11-24
**URL:** https://www.nanunana-tiengduc.com
**Business type:** Local service / education (language school + study-abroad consultancy, Hà Nội & TP.HCM)
**Pages analyzed:** all 56 sitemap URLs for technical checks, plus 6–10 key VI pages for each other category

---

## Executive summary

**Overall GEO score: 59/100 (Poor, just under Fair)**

The site itself is strong. Every page is server-rendered, the canonicals, hreflang, sitemap and llms.txt are all clean, and the guide pages (quick answer, question-style H2s, official sources, a source-check date) are among the easiest formats for AI to quote. The score is held down by what happens off the site. AI engines find almost no independent mentions of "NaNu NaNa" and no Wikidata or LinkedIn entity. On top of that, the brand name searches as dictionary words.

| Category | Score | Weight | Weighted |
|---|---|---|---|
| AI Citability | 72/100 | 25% | 18.0 |
| Brand Authority | 18/100 | 20% | 3.6 |
| Content E-E-A-T | 66/100 | 20% | 13.2 |
| Technical GEO | 91/100 | 15% | 13.7 |
| Schema & Structured Data | 56/100 | 10% | 5.6 |
| Platform Optimization | 52/100 | 10% | 5.2 |
| **Overall** | | | **59/100** |

Platform sub-scores: Google AI Overviews 60 · ChatGPT 48 · Perplexity 50 · Gemini 50 · Bing Copilot 50.

---

## Critical

1. **Almost no brand presence off the site.** There is no Wikipedia, Wikidata or LinkedIn company page, and no Reddit, Voz or Webtretho mentions. The only press piece found is one founder profile on vietbao.vn, which is probably sponsored. In searches for "du học nghề Đức", "thi Goethe Hà Nội" and similar, the results go to TopCV, CareerLink, VnExpress, Tuổi Trẻ, goethe.de and other consultancies. *Fix:* earn real mentions in the press and in directories, get listed as a Goethe partner if that applies, add a LinkedIn company page, and create a Wikidata item once there are 2–3 independent sources.

## High

2. **The homepage has claims that can't be checked:** "100% Đậu APS & Visa", "1.000+ học viên" and "hàng đầu". AI tends to discount claims like these, and they break the project's own rule against unverified claims. *Fix:* give the basis and the time period (for example "X/Y hồ sơ từ 2023–2026"), or remove them.
3. **The homepage has no paragraph that defines the brand.** Nothing says plainly what NaNu NaNa is: the legal name, the year it was founded, the two addresses and what it offers. That is the passage AI quotes when someone asks about the brand. The hero slogan alone scores about 10/100 for citability.
4. **The guide pages have no author or reviewer**: /du-hoc-duc, /du-hoc-nghe, the job pages, /chi-phi-du-hoc-duc and /thi-goethe. *Fix:* add a visible line such as "Biên soạn / Kiểm duyệt: …" linked to an author page, plus Article schema with `author`, `datePublished` and `dateModified` (use the existing source-check date).
5. **Business registration details are not shown.** The footer has no tax code (MST) and no certificate for running a study-abroad consultancy. Vietnamese users check for this, and so do AI tools. Publish only the real numbers. (This is still open from the Nov 11 list.)
6. **No team page with real content** (the audit found none in the sitemap, so check whether one exists). The claim that teachers have lived in Germany is never backed by named teachers.
7. **Bing and Google Business Profile not confirmed.** The homepage has no `msvalidate.01` tag and no IndexNow key. Verify Bing Webmaster Tools by importing from Search Console, since ChatGPT and Copilot both use Bing's index. Claim or verify a Google Business Profile for both branches and link them in the schema.
8. **Course schema is thin.** It has no `offers` (the prices are already shown on the site, e.g. A1 13.800.000 VND) and no `hasCourseInstance` (online, Hà Nội, HCM).

## Medium

9. Schema references are inconsistent. The `provider` and `hiringOrganization` blocks repeat the name, and one has a `sameAs` pointing back at the site itself. Change them to `{"@id": "…/#organization"}`. Each branch (#office-hanoi) is also defined twice with different data, so define it once.
10. There is no `WebSite` node, and the founder `Person` has only a name. Give her an `@id`, a `jobTitle` and `sameAs` links.
11. The branch LocalBusiness entries lack `geo`, `openingHoursSpecification`, a Hà Nội `postalCode` and an `image`. Fill these in only once the real values are known.
12. The JobPostings lack `validThrough`, and `baseSalary` too if a salary is published.
13. Two pages are thin: /dia-diem/ha-noi has about 249 words, and /niveau goes from H1 straight to H3s. Add H2s plus details per level: minutes per session, sessions per week, months to finish, maximum class size, and the target Goethe exam.
14. /chi-phi-du-hoc-duc cites only one source. Give each figure its own source and add a cost table (visa fee, Sperrkonto, insurance, APS).
15. The homepage and /de pages are about 540 KB of HTML (86 inline RSC chunks). That's a risk for LCP and INP on mobile. Trim what the client components serialize. No Core Web Vitals data was collected because the free PageSpeed quota ran out, so measure manually.
16. The "6+ năm kinh nghiệm" claim conflicts with the founding date of 05/2023 in the press article. Make it clear what the 6 years refers to.
17. TikTok is the founder's personal account (@phuongnguyenvlogg). Label it as hers in the Person schema, or create a brand account.
18. There's no community validation. Take part genuinely, without seeding, in "Du học Đức" Facebook groups, r/germany and Voz. Embed your YouTube explainers on the matching guide pages using `VideoObject`.

## Low

19. There is no visible date on /lich-hoc. It only says "cập nhật thường xuyên".
20. There is no terms page and no editorial-policy page explaining how the guides get checked.
21. http://nanunana-tiengduc.com takes two redirects to reach www. Make it a single redirect.
22. /de pages respond more slowly (about 0.5 s vs 0.15 s), which looks like edge cache misses.
23. HSTS lacks `includeSubDomains; preload`, the CSP has no `script-src`, and the HTML responses send `access-control-allow-origin: *`.
24. robots.txt contains a non-standard `Host:` line. It can be removed.
25. The `speakable` property isn't used anywhere.

---

## What's working (keep it)

- SSR and prerendering on Vercel; all 56 URLs return 200 in 0.15–0.6 s.
- Self-referencing canonicals; vi/de/x-default hreflang on every page and in the sitemap; complete OG and Twitter tags.
- robots.txt allows every AI crawler; llms.txt is live and well formed.
- The guide format: "Trả lời nhanh" box, question H2s, a "Nguồn:" line on every section, and the "Kiểm tra nguồn ngày 11/12 tháng 11, 2026" line.
- Strongest passages: the Sperrkonto figure on /chi-phi-du-hoc-duc and the quick-answer box on /du-hoc-nghe/dieu-duong. Both score about 85–90 for citability.
- BreadcrumbList, Course, JobPosting, LocalBusiness and FAQPage markup already exist, all as clean JSON-LD.
- Legal name, both addresses, phone number, Google reviews, privacy policy, and a cookie banner that lets visitors decline everything.

---

## Quick wins (this week)

1. Rewrite or remove the "100% / 1.000+ / hàng đầu" claims, and add a short paragraph defining the brand to the homepage.
2. Add Article schema with `dateModified`, a visible "Cập nhật" date and an author line to the 10 or so guide and job pages.
3. Add `offers` and `hasCourseInstance` to the Course schema, a `WebSite` node, and `@id`-only references.
4. Verify Bing Webmaster Tools, submit the sitemap, and add IndexNow.
5. Create a LinkedIn company page and add it to `sameAs`.

## 30-day plan

**Week 1: Trust and claims.** Fix the homepage claims and add the brand paragraph. Publish the tax code (MST) and licence if you have one. Add author lines to the guide pages.
**Week 2: Schema.** Add Article, the Course offers and instances, and the WebSite node; clean up the Organization and branch nodes; add founder Person sameAs links.
**Week 3: Off-site entity.** Set up the Google Business Profiles for both branches, LinkedIn, and Bing Webmaster Tools. Start pitching 1–2 press or partner pieces.
**Week 4: Content.** Expand /niveau, the level pages and the location pages; add a sourced cost table; build a team page; add 2–3 student stories (with consent and real numbers only). Then re-audit and compare.

---

## Method and limits

The scores come from five specialist checks of the live site, plus a weighted combination. Web searches ran from a US location, not google.com.vn, so local Vietnamese rankings may differ. From the outside, the audit could not see Search Console, Bing, Google Business Profile, follower counts or Core Web Vitals field data. The /de pages were covered by the technical checks but not by the content or schema checks.
