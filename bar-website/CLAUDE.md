# Context for Claude Code

This project started in a claude.ai chat. This file carries over what was decided there,
so you don't need to re-ask. Read it together with README.md.

## What this is
A website for a friend's newly opened draft-beer bar in South Korea. I (Harrison) am
building it for free as a favor. The bar is called **homie032** (always lowercase) (Korean listing: 호미032).
Real details come from its Naver place listing (https://naver.me/GtYfdrew, place id 3508655249):
인천 미추홀구 매소홀로 262 1층 1062호 (학익동), 매일 17:30–01:00, 0507-1324-3086,
Instagram @_homie032. The menu in index.html mirrors that listing — if the listing changes,
update the site. Naver flags its hours as unconfirmed; check them with the friend. Site copy is English, except the 오시는 길 (Visit) section, which stays Korean
(`lang="ko"` on that section) — Harrison's call. Title/og/schema keep 호미032 for Naver search;
talk to me in English or Korean.

## The bar (from photos)
High-ceilinged industrial space: exposed concrete, red sprinkler pipes, U-shaped warm wood
counter with stainless bar top, black bar stools, a sculpted beer tap tower, cordless
green-shade bottle lamps on the counter, framed photos + large fabric prints on one wall,
very dim lighting. Logo: black-and-white hand-drawn illustration of five friends with
beers and bottles, in a white circle (images/logo.png is cropped from a low-res
screenshot — replace with the original file when I get it).

## Design decisions (keep these)
- Dark, low-light mood matching the bar. Colors: background #0E0D0B, alt section #16140F,
  borders #2A261E / #3A342A, text #EDE6D8, body muted #B9B0A0, labels #A89F8C,
  accent amber #E2B06E (from the lamp glow).
- Fonts: Nanum Myeongjo (headings), Noto Sans KR (body), via Google Fonts.
- Sections in order: logo intro → hero photo ("Lights down, glass up.") → 소개 → 메뉴
  (생맥주 / 위스키·칵테일 / 안주) → 공간 ("Warm wood, low light." — wood + lamp-glow photos from the bar's own Naver listing, one large feature + two) → 오시는 길 (hours, address, map,
  네이버 지도 / 카카오맵 / 인스타그램 buttons) → footer (미성년자 주류 판매 금지 notice).
- Primary CTA was meant to be 네이버 예약, but the listing has no booking set up yet, so the nav
  CTA is Call to Book (tel:). Swap in the 네이버 예약 link once the friend enables it.
- Hero links are round logo buttons (Naver N, Instagram glyph) in the site's accent: transparent
  with an amber outline and amber icon, filling amber with a dark icon on hover — not brand
  colors (Harrison's call). Each has a screen-reader label. The Visit section's 네이버 지도 / 카카오맵 /
  인스타그램 buttons stay as Korean text buttons.
- Hero copy was written as a placeholder; the friend may change it.
- Photos: use only, and all of, the bar's own photos from its Naver listing (8 business-uploaded
  images: 7 in the photo strip + 1 in the menu-image slot; no visitor review photos). Hero = lamp
  on the counter; About = staff in logo shirts + B&W "Behind the bar" strip (3 setup shots);
  Space = beer + lamp feature, front glass at night, counter + stools. If the listing gets new
  photos, re-pull them rather than adding photos from elsewhere.

## Animations (all pure CSS scroll-driven, no JS — keep it that way if possible)
- Intro: full-screen white stage with the logo (the logo's white circle blends into it) and
  "homie032"; logo fades in on load, then the whole white stage fades out on scroll into the
  dark site, and back in when scrolling up. `#intro` (~220vh) + sticky `.intro-stage`.
  (Replaced an earlier 3×3 logo-split animation at Harrison's request.)
- "Pour one" button on the logo screen: plays a full-screen line-drawn tap filling a pint (amber
  beer, foam, bubbles), then the screen dims to the site's dark color ("lights down"), jumps to
  the hero behind it and fades out (~3.5s; scrolling locked meanwhile). Time-based CSS keyframes
  under `.pour.on`, triggered by a small inline script. Reduced motion: jumps straight to the
  hero. Without JS the button is a plain #top link. Scrolling past the logo still fades it.
- Beer glass fixed bottom-right: fills from empty to full with page scroll progress,
  drains when scrolling up; foam appears after the first bit of fill; small rising bubbles.
- Hero photo slow parallax/zoom + darkening on scroll; sections and menu rows rise in;
  photos unveil with clip-path; space photos staggered.
- Must respect prefers-reduced-motion and degrade to a static page where
  `animation-timeline` is unsupported.
- Scroll-driven animations may only animate transform and opacity (GPU-friendly). Animating
  height or background-color made the browser redo layout/paint on every scroll frame and
  skip frames: the beer glass now fills by sliding the liquid up (translateY), and the hero
  darkens via the opacity of a solid overlay (0.611 x 0.9 = the original 0.55).
- Space is a slideshow: centred photo with faded, smaller neighbours peeking at the sides; it
  loops endlessly in the direction you move (copies of the end photos at each end, swapped
  invisibly), with arrows, dots, arrow keys, swipe/drag, tap-a-side-photo, and 5s autoplay
  (only while on screen; pauses on hover/focus; off for reduced motion). Small inline script;
  without JS it falls back to a plain scroll-snap strip. A deliberate exception to "no JS".
- Photo reveals are only fade + small rise: no zoom (neighbours overlapped) and no clip-path wipe
  (the top of the photo looked cut off for a moment).
- Phones / touch screens (max-width 760px or hover:none): no hero drift and no photo wipe-ins,
  only a soft opacity fade — address-bar resizing made those image animations jump. Photos are
  not lazy-loaded (page is ~1 MB) so slideshow photos never pop in mid-slide.
- Slideshow swipe only starts on a clearly sideways move; a browser-cancelled touch snaps back.
  Autoplay holds while the page is scrolling.
- Keep scrolling cheap around Space/Visit: the darkened map iframe doesn't animate and sits on its
  own layer (contain: paint, translateZ); no backdrop-filter blurs on buttons over photos.

## Infrastructure decisions
- Zero-cost goal: only expense should be the domain.
- Hosting: Cloudflare Workers with static assets (free, commercial use allowed). Harrison's
  dashboard no longer offers Pages for Git repos, so it's a Worker named `homie032-website`
  built from GitHub on every push to main: deploy command `npx wrangler deploy`, no build
  command. Config: `wrangler.json` at the repo root (assets dir `./bar-website`);
  `bar-website/.assetsignore` keeps CLAUDE.md / README.md off the live site. NOT Vercel
  Hobby — its terms are non-commercial only, and this is a business site.
- Domain: register under the friend's account, not mine. .com → buy on Cloudflare
  Registrar (cheapest, DNS automatic). .kr / .co.kr → Cloudflare doesn't sell these;
  buy at Gabia/Whois/Cafe24 and point nameservers to Cloudflare. Check renewal price.
- Email: Cloudflare Email Routing (free forwarding) unless they need to send from the
  domain (then Google Workspace / Naver Works, paid).
- Static site is enough; no backend.

## Korea-specific priorities
- 네이버 스마트플레이스 matters more than the website for discovery — friend should register
  it; the site's address field should link to it.
- 카카오맵 place registration (free).
- Instagram is likely the main marketing channel; the site is a branding page + link hub.
- Reservations: 네이버 예약 (free basic, fee if taking Naver Pay) or 캐치테이블 (paid).

## Deploy checklist
1. Get real info from the friend (name, menu/prices, hours, address, original photos/logo).
2. Clean up code (inline styles → CSS file is optional), convert photos to WebP.
3. GitHub repo → Cloudflare Workers (see Hosting above; `wrangler.json` already in the repo).
4. Buy domain (friend's account) → add custom domain in Pages (HTTPS is automatic).
5. OG meta tags with absolute image URL so KakaoTalk/Instagram link previews look good.
6. Register with 네이버 서치어드바이저 (ownership + sitemap) and Google Search Console.
7. Link the site from 스마트플레이스, Instagram bio; link 네이버 예약 from the site.
8. Decide how menu updates happen — maybe move the menu to a Notion page / Google Sheet
   the friend can edit, if frequent changes would make me the bottleneck.

## Not done yet
- A separate fixed-width mobile mockup existed in the canvas but was static; the real
  page is responsive, so just make sure index.html looks right at phone width.
- Map is an OpenStreetMap iframe (free, no key), CSS-darkened. Swap for a Naver/Kakao map embed
  if wanted (those need an API key).
- 소개 section copy is sample text I wrote; the friend should replace it.
