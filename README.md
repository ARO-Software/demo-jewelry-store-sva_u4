# مجوهرات ست الحبايب — Demo Site

**Business:** مجوهرات ست الحبايب (Sit Al-Habayeb Jewellery)
**Category:** jewelry store
**pitch_type:** site
**Build date:** 2026-07-01
**Demo URL:** https://aro-software.github.io/demo-jewelry-store-sva_u4/

---

## Overview
Arabic-first, RTL (`<html dir="rtl" lang="ar">`) single-page static demo for a family gold
jeweller in Amman, Jordan. Warm heritage luxury gold art direction — deep bordeaux/plum +
warm gold + cream, elegant Arabic serif display (Amiri) paired with Tajawal body and
El Messiri accent, subtle arabesque hairline motifs.

## Sections
- **البطل / Hero** — generated Arabic CSS/SVG logotype, tagline, WhatsApp CTA, trust badges (4.8★, 24/7).
- **من نحن / About** — heritage & trust story, four value cards.
- **المجموعات / Collections** — خواتم، قلائد، أساور، أطقم الزفاف، تصميم خاص، أقراط.
- **المعرض / Gallery** — 5 local photos, gentle zoom on hover.
- **الزيارة / Visit** — hours (مفتوح ٢٤ ساعة يوميًا), address, phone, Google Maps `<iframe>` (lazy), الاتجاهات button.
- **تواصل / Contact** — prominent WhatsApp CTA + phone.
- **Footer** — `Demo by ARO Solutions`, credibility line linking aro.solutions, portfolio proof (Khalili Jewellery).

## Business data
- **WhatsApp:** https://wa.me/962795551194 (display: +962 7 9555 1194)
- **Hours:** مفتوح ٢٤ ساعة يوميًا
- **Address:** شارع السلطان قلاوون ٦٤، عمّان، الأردن
- **Rating:** 4.8 ★ on Google

## Tech notes
- Single self-contained `index.html`; assets in `/assets/` (photo-1…photo-5.jpg), local only.
- No logo file — Arabic wordmark is CSS/SVG typography.
- Motion: IntersectionObserver scroll-reveal, hero entrance, sticky condensing header,
  smooth-scroll nav, gentle gallery zoom — all transform/opacity, wrapped in
  `@media (prefers-reduced-motion: reduce)`.
- Fonts via Google Fonts CDN only. No trackers, no localStorage dependencies.
- Mobile-first (375px), tap targets ≥ 44px, fluid `clamp()` type, no horizontal overflow.

---
Demo by ARO Solutions
