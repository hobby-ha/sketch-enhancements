# Sketchbball.com — Enhancement Plan

> **Audit Date:** May 17, 2026  
> **Site:** [sketchbball.com](https://sketchbball.com)  
> **Stack:** React SPA (CRA) · AWS S3 + CloudFront · Google Fonts (Outfit) · GA4  

---

## Executive Summary

Sketchbball.com is a Hong Kong-based amateur basketball league platform with solid data infrastructure — 6+ active divisions, live standings, schedules, and a news system. However, the site suffers from **dead-end pages, missing SEO, and shallow user experience**. Seven of eight sub-sections are empty, team/game detail pages don't exist, and the homepage is just 8 logo links. The core data is good — the presentation layer needs investment.

**Estimated total effort:** ~80–120 hours for all recommendations (~40h for Tier 1 priorities).

---

## Current State

### ✅ What's Working

| Area | Notes |
|------|-------|
| Core data | Standings, schedules, game results across 6+ divisions |
| Performance | ~55ms TTFB via CloudFront (ICN57-P2, Seoul edge) |
| News system | Announcements, availability forms, rule books |
| Auth | Google + Facebook social login |
| Privacy policy | Well-structured legal page |
| Responsive | Viewport meta set, mobile-friendly |
| Security | HTTPS, AWS SSE encryption, no sensitive data exposed |

### ❌ What's Broken / Missing

| Issue | Severity |
|-------|----------|
| 7 of 8 sub-sections render blank (Premium, International, Youth, Club, Korea, HKKBA, World Cup) | 🔴 Critical |
| Statistics & Shop pages return empty shells | 🔴 Critical |
| Zero SEO (no meta description, no OG tags, no h1, no sitemap) | 🔴 Critical |
| No match detail pages (clicking a game result reloads homepage) | 🔴 Critical |
| No team profile pages (standings team links go to random articles) | 🔴 Critical |
| Copyright says 2021 (5 years outdated) | 🟡 High |
| No About page, no Contact page | 🟡 High |
| Social links require login to view | 🟡 High |
| Carousel is passive (images with no links or CTAs) | 🟢 Medium |
| No player profiles or individual stats | 🟢 Medium |
| No live score or notification system | 🟢 Medium |

---

## Enhancement Roadmap

### Tier 1 — Critical (Week 1–2)  
**Effort: ~20 hours**

These are the items that hurt the site the most right now — empty pages, broken navigation, and zero discoverability.

#### 1.1 Fix Dead Pages
- **Sub-league pages** (Premium, International, Youth, Club, Korea, HKKBA, World Cup): Add a "Coming Soon" banner with an email signup for updates. If any have content, surface it. If they require auth, redirect to login.
- **Statistics page**: Either implement stats views (league leaders, team stats) or show a login gate with context about what's available post-login.
- **Shop page**: If there's no shop, either remove the nav link or add a "Coming Soon" page with a mailing list signup.

#### 1.2 SEO Foundation
```html
<!-- Current (broken): -->
<meta name="SKETCH" content="SKETCH BaseketBall"/>

<!-- Fix: -->
<meta name="description" content="SKETCH Basketball — Hong Kong's premier amateur basketball league. 
Live standings, schedules, stats, and registration across 8 divisions."/>

<!-- Add Open Graph: -->
<meta property="og:title" content="SKETCH Basketball — Hong Kong Amateur League"/>
<meta property="og:description" content="Live standings, schedules, and registration for Hong Kong's largest amateur basketball community."/>
<meta property="og:image" content="https://sketchbball.com/og-image.png"/>
<meta property="og:url" content="https://sketchbball.com"/>
<meta property="og:type" content="website"/>

<!-- Add Twitter Card: -->
<meta name="twitter:card" content="summary_large_image"/>

<!-- Add structured data: -->
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "SportsOrganization",
  "name": "SKETCH Basketball",
  "url": "https://sketchbball.com",
  "description": "Hong Kong amateur basketball league",
  "location": { "@type": "Place", "name": "Hong Kong" }
}
</script>
```

- Add descriptive `<title>` tags per route (e.g., "Standings — SKETCH Basketball")
- Add `<h1>` to every page
- Generate a proper `sitemap.xml`
- Add `rel="canonical"` links

#### 1.3 Fix Navigation Bugs
- **Team links in standings** should go to team profile pages (or at minimum, link to the team's schedule)
- **Game result cards** should link to match detail pages with box scores
- Add active state highlighting to the current nav item

#### 1.4 Match Detail Pages
Minimum viable match detail page:
- Team names, logos, final score
- Quarter-by-quarter scoring
- Location and date/time
- List of players with points scored
- Link back to standings / schedule

**Data model** (if not already in backend):
```
Match: id, division, home_team, away_team, home_score, away_score,
       date, time, venue, status (upcoming/live/final),
       quarter_scores: [{home, away}, ...],
       players: [{team, name, points, rebounds, assists, ...}]
```

---

### Tier 2 — High Impact (Week 3–4)  
**Effort: ~30 hours**

#### 2.1 Homepage Redesign
Current state: 8 logo cards. That's it.

Proposed layout:
```
┌─────────────────────────────────────────┐
│  NAV BAR                                 │
├─────────────────────────────────────────┤
│  HERO: Featured game this week           │
│  [Team A] vs [Team B]                   │
│  📍 Venue · 🕐 Date · [View Schedule]    │
├─────────────────────────────────────────┤
│  THIS WEEK'S GAMES (4 cards)             │
│  [Game Card] [Game Card] [Game Card] ... │
├─────────────────────────────────────────┤
│  LATEST RESULTS (4 cards)               │
│  [Result Card] [Result Card] ...         │
├─────────────────────────────────────────┤
│  DIVISION STANDINGS PREVIEW              │
│  [Hong] [Kong] [Beginners] — top 3 each  │
├─────────────────────────────────────────┤
│  LATEST NEWS (3 headlines)               │
├─────────────────────────────────────────┤
│  FOOTER                                  │
└─────────────────────────────────────────┘
```

#### 2.2 Team Profile Pages
Each team gets a dedicated page:
- Team logo, name, division
- Current roster with jersey numbers
- Win/loss record, streak, point differential
- Upcoming schedule filtered to this team
- Recent results (last 5 games)
- Season history (past seasons' records)

#### 2.3 About & Contact Pages
- **About:** What is SKETCH? History, mission, divisions overview, how to join
- **Contact:** Email form or at minimum the `sketchbballdev@gmail.com` prominently displayed
- Add both to the footer navigation

#### 2.4 Fix Social Media Links
- Link to actual public Instagram/Facebook profiles (not login walls)
- If profiles are private, add a note: "Follow us on Instagram (private — request to follow)"

#### 2.5 Housekeeping
- Update copyright to 2026
- Fix "BaseketBall" typo in meta tag
- Add favicon variants (32×32, 180×180)
- Add loading skeletons for data-dependent sections
- Add error boundaries in React for graceful failure

---

### Tier 3 — Medium Term (Month 2–3)  
**Effort: ~40 hours**

#### 3.1 Player Profiles & Statistics
- Individual player pages: name, photo, team(s), career stats
- League leaders: PPG, RPG, APG, SPG, BPG — sortable tables
- Per-game box scores with player stat lines
- Season/career high tracking

#### 3.2 Enhanced Schedule
- Filter by division, team, venue, date range
- Calendar export (.ics) for team schedules
- "My Teams" — logged-in users can bookmark teams for a personalized schedule view

#### 3.3 Photo Galleries
- Game photo uploads (admin-driven or community submissions)
- Gallery page per game / per team
- Social sharing optimized

#### 3.4 Notifications
- Email newsletter for schedule updates and results
- Optional push notifications for game start/end
- "Follow a team" to get team-specific updates

#### 3.5 Live Scoring
- Real-time score updates during games
- Simple admin panel for score entry
- "LIVE" badge on ongoing games

---

### Tier 4 — Long-Term Vision (Month 4+)  
**Effort: Ongoing**

#### 4.1 Multi-Language Support
The site already has Korean content in news articles. Formalize i18n:
- English, Korean, Traditional Chinese
- Language switcher in nav

#### 4.2 Mobile App Companion
- React Native app reusing the API
- Push notifications for followed teams
- Score entry from courtside

#### 4.3 Historical Archives
- Past season data (S01–S09)
- All-time records and hall of fame
- Season-by-season champions page

#### 4.4 Community Features
- Player of the Week / Game voting
- Comment/discussion on game results
- Photo/video uploads from players

#### 4.5 Sponsorship & Monetization
- Sponsor logo placements on game/team pages
- Shop with league merchandise
- Premium tier: advanced stats, video highlights, priority registration

---

## Technical Recommendations

### Architecture
| Current | Recommended |
|---------|-------------|
| CRA (unmaintained) | Vite or Next.js |
| Client-side only | SSR for public pages (Next.js) |
| No API layer visible | REST or GraphQL API for mobile app readiness |
| Single JS bundle | Code splitting per route |

### SEO Quick Wins (Copy-Paste Ready)
Add to `public/index.html` `<head>`:

```html
<!-- Primary Meta -->
<title>SKETCH Basketball — Hong Kong Amateur League</title>
<meta name="description" content="Live standings, schedules, and registration for Hong Kong's premier amateur basketball league across 8 divisions."/>
<link rel="canonical" href="https://sketchbball.com"/>

<!-- Open Graph -->
<meta property="og:site_name" content="SKETCH Basketball"/>
<meta property="og:title" content="SKETCH Basketball — Hong Kong Amateur League"/>
<meta property="og:description" content="Live standings, schedules, stats, and registration."/>
<meta property="og:image" content="https://sketchbball.com/og-image.png"/>
<meta property="og:url" content="https://sketchbball.com"/>
<meta property="og:type" content="website"/>

<!-- Twitter -->
<meta name="twitter:card" content="summary_large_image"/>
<meta name="twitter:title" content="SKETCH Basketball"/>
<meta name="twitter:description" content="Hong Kong's premier amateur basketball league."/>
<meta name="twitter:image" content="https://sketchbball.com/og-image.png"/>

<!-- Structured Data -->
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "SportsOrganization",
  "name": "SKETCH Basketball",
  "url": "https://sketchbball.com",
  "description": "Hong Kong amateur basketball league with multiple divisions including Hong, Kong, Beginners, Pro-Am, and more.",
  "location": { "@type": "Place", "name": "Hong Kong" },
  "sameAs": [
    "https://www.instagram.com/sketchbball",
    "https://www.facebook.com/sketchbball"
  ]
}
</script>
```

### Performance (Already Good, Can Improve)
- ✅ CloudFront CDN (Seoul edge) 
- ✅ Gzip/brotli via CloudFront
- 📝 Add `Cache-Control` headers for static assets
- 📝 Lazy-load carousel images
- 📝 Preload the Outfit font
- 📝 Consider CloudFront Functions for per-route SSR redirects

---

## Summary by Priority

| # | Task | Effort | Tier |
|---|------|--------|------|
| 1 | Fix 7 empty sub-section pages | 3h | 🔴 Tier 1 |
| 2 | Add meta tags, OG tags, structured data | 2h | 🔴 Tier 1 |
| 3 | Fix team + game link routing | 2h | 🔴 Tier 1 |
| 4 | Build match detail page | 6h | 🔴 Tier 1 |
| 5 | Add h1 + descriptive titles per page | 2h | 🔴 Tier 1 |
| 6 | Generate sitemap.xml | 1h | 🔴 Tier 1 |
| 7 | Fix Statistics & Shop dead pages | 4h | 🔴 Tier 1 |
| 8 | Redesign homepage | 8h | 🟡 Tier 2 |
| 9 | Build team profile pages | 10h | 🟡 Tier 2 |
| 10 | About + Contact pages | 4h | 🟡 Tier 2 |
| 11 | Fix social media links | 1h | 🟡 Tier 2 |
| 12 | Update copyright + fix typos | 1h | 🟡 Tier 2 |
| 13 | Player profiles + league leaders | 12h | 🟢 Tier 3 |
| 14 | Schedule filters + calendar export | 8h | 🟢 Tier 3 |
| 15 | Photo galleries | 8h | 🟢 Tier 3 |
| 16 | Notifications system | 8h | 🟢 Tier 3 |
| 17 | Live scoring | 12h | 🟢 Tier 3 |

---

*Generated by Hermes Agent · [github.com/nousresearch/hermes-agent](https://github.com/nousresearch/hermes-agent)*
