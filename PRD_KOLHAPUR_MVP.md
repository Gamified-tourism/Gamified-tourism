# SANCHARA — Product Requirements Document (PRD)

**Version:** 1.0  
**Status:** Baseline for Kolhapur MVP implementation  
**Date:** 15 December 2026  
**Repository:** https://github.com/Gamified-tourism/Gamified-tourism  
**Product:** SANCHARA — Discover. Explore. Experience.  
**Initial market:** Kolhapur, Maharashtra, India  
**Languages:** Marathi (mr), English (en), Hindi (hi)

## 1. Product definition

SANCHARA is a location-based, story-driven gamified tourism platform. It helps visitors discover real destinations, understand their documented history and cultural context, follow curated journeys, complete safe missions and quizzes, earn progression rewards, and record completed visits in a digital Adventure Passport.

The tourism experience is primary. Game mechanics motivate discovery and learning; they must not distort historical facts, encourage unsafe access, or make access to a religious/cultural site conditional on gameplay.

## 2. Product outcomes

1. Make Kolhapur destinations discoverable through a usable map and structured destination pages.
2. Provide reliable, source-attributed tourism content in Marathi, English and Hindi.
3. Let visitors follow curated tours and understand the next stop.
4. Provide reusable mission and quiz mechanics linked to destinations.
5. Record progress and award XP/rewards exactly once for each eligible completion.
6. Provide a personal Adventure Passport.
7. Let authorised editors maintain content without shipping a new app release.

### Success measures for the pilot

- At least 30 reviewed destination records before public pilot.
- At least 3 field-checked tour routes before enabling route completion rewards.
- 100% of published destination records have a named source, source URL, reviewer and verification date.
- 100% of reward transactions are server-authoritative and idempotent.
- No mission requires entering a restricted, unsafe or non-public area.
- Core flows pass the acceptance tests in this PRD on supported mobile and desktop viewports.

Targets are release criteria, not claims about current completion.

## 3. Users and permissions

### Guest explorer
Can browse public city, destination, tour and story content; can view the map and preview missions. Cannot retain synced progress until creating an account. Local-only saved items may be considered later.

### Registered explorer
Can save destinations, start tours, submit missions/quizzes, earn XP, collect badges and view the Adventure Passport.

### Content editor
Can create/edit draft destination, translation, media, source, tour, mission and quiz records for assigned city. Cannot publish own unreviewed historical content unless separately authorised.

### Reviewer / city administrator
Can verify sources, approve/reject content and publish approved content for assigned city.

### Super administrator
Can manage users, roles, city configuration, reward rules and audit records.

Backend permissions must enforce every role. Hiding UI controls is not authorisation.

## 4. MVP scope

### Included
- Responsive web application built on the existing React + TypeScript + Vite project.
- Capacitor packaging path for Android and iOS after responsive web acceptance.
- Supabase Auth, PostgreSQL and Storage for the initial backend.
- MapLibre map interface using a compliant map tile/data provider.
- Kolhapur city and district destination catalogue.
- Destination details with multilingual text and source attribution.
- Search, category filters and nearby discovery.
- Curated tours with ordered stops and route-status metadata.
- Tour start, pause/resume and stop completion.
- Reusable mission templates: location check-in, QR check-in, observation, quiz and photo evidence (moderated).
- Quiz questions, answer validation and explanations.
- Server-side XP ledger, badge criteria and Adventure Passport.
- Basic Time Traveller: sourced historical timeline and then/now media comparison.
- Basic admin content workflow: draft → review → approved → published.
- User profile, language preference, consent and account controls.

### Explicitly excluded from MVP
- Social feed, direct messaging and friend graph.
- Live multiplayer, teams and competitive leaderboards.
- Booking engine, payment processing, commissions or accommodation reservations.
- AI-generated historical claims or unreviewed AI narration.
- AR navigation, live 3D reconstruction or advanced 360° tours.
- Dynamic transport pricing and third-party booking integrations.
- Automated route claims until route data has been field checked.

These may be evaluated after the Kolhapur pilot using evidence from user testing.

## 5. Navigation and information architecture

Primary navigation uses five destinations:
1. Home — continue exploring, featured tours, active mission and progress summary.
2. Explore — city map, search, category filters and destination list.
3. Tours — curated journeys, tour details and active tour.
4. Passport — stamps, XP, badges and completed destinations.
5. Profile — account, language, privacy, permissions and settings.

The ten MVP screen groups are: onboarding/welcome, home, explore map, destination detail, guided tour, mission, quiz, Time Traveller, Adventure Passport, and profile/settings. Login/register and admin are supporting flows, not substitutes for these ten screens.

## 6. Functional requirements and acceptance criteria

### AUTH — Authentication and guest access
- AUTH-01: A visitor can enter guest mode without creating an account.
- AUTH-02: A user can register and sign in using the configured Supabase Auth provider(s).
- AUTH-03: Invalid credentials and network errors produce actionable, non-technical messages.
- AUTH-04: When a guest attempts a progress-saving action, the app explains why sign-in is needed and returns the user to the intended action after successful authentication.
- AUTH-05: A user can sign out and request account deletion.
**Acceptance:** Guest can browse; registered user can sign in/out; protected operations reject unauthenticated requests at the backend.

### HOME — Home dashboard
- HOME-01: Display current city, featured tours, continue-tour state, nearby destinations and explorer progress.
- HOME-02: Empty states appear when no tours or nearby destinations are available.
- HOME-03: Home cards navigate to the corresponding detail screen.
**Acceptance:** Every card opens the correct record; no hard-coded fake progress is shown for a new user.

### EXPLORE — Map and destination discovery
- EXP-01: Display published destinations for the selected city.
- EXP-02: Support list/map toggle, category filters and text search.
- EXP-03: Ask for foreground location permission only when the user invokes nearby/location-dependent functionality.
- EXP-04: If location permission is denied or unavailable, retain manual map and list browsing.
- EXP-05: Show loading, no-results, offline/error and location-denied states.
- EXP-06: Use verified coordinates only; unverified coordinates cannot be used for navigation or check-in geofences.
**Acceptance:** Filters and search return matching published records; map pins open the correct detail; denied location does not block browsing.

### DESTINATION — Destination details
- DEST-01: Display name, category, hero media, description, location, visitor information and source citations.
- DEST-02: Display language content for the selected locale; use a clearly labelled fallback when translation is unavailable.
- DEST-03: Distinguish documented history, religious/traditional belief, folklore and oral history.
- DEST-04: Show last-verified date for time-sensitive visitor information.
- DEST-05: Do not publish invented fees, timings, access rules or accessibility claims.
**Acceptance:** Each published page includes source metadata and a visible content status; missing data is shown as “Not confirmed” rather than guessed.

### TOURS — Guided journeys
- TOUR-01: Show published tours with title, theme, estimated duration only when verified, travel mode and route status.
- TOUR-02: Show ordered stops and a map/list overview.
- TOUR-03: Allow registered users to start, pause, resume and complete a tour.
- TOUR-04: Mark a stop complete only after its configured completion condition passes.
- TOUR-05: Do not show a turn-by-turn route or exact ETA until a routing provider result or field-verified route is stored.
- TOUR-06: Clearly label proposed/unverified routes as drafts and disable completion rewards for them.
**Acceptance:** Stop order is deterministic; pause/resume preserves progress; draft routes cannot award tour-completion rewards.

### MISSION — Reusable mission engine
- MISS-01: Each mission has type, instructions, language variants, destination/tour association, eligibility, verification rule, reward rule, safety note and status.
- MISS-02: Support location check-in, authorised QR check-in, observation, quiz and moderated photo evidence.
- MISS-03: Location missions validate GPS accuracy, geofence radius and server-side rules; radius is configured per destination.
- MISS-04: Provide QR/manual alternative where appropriate; no user is forced to share continuous/background location.
- MISS-05: Prevent duplicate completion and replay abuse.
- MISS-06: Never direct a player into restricted, unsafe or non-public areas.
**Acceptance:** Valid attempt creates one completion; invalid/out-of-radius attempt creates no reward; duplicate request returns the original completion without a second reward.

### QUIZ — Knowledge quests
- QUIZ-01: Questions support single/multiple choice as configured, answer explanation, difficulty and language.
- QUIZ-02: Answers are validated server-side.
- QUIZ-03: Score and XP are calculated from versioned quiz rules.
- QUIZ-04: A completed attempt records the quiz/content version used.
**Acceptance:** Correct/incorrect answers show explanations; replay policy is applied consistently; client cannot alter score or XP.

### REWARD — XP, badges and progression
- REWARD-01: XP is written to an immutable transaction ledger.
- REWARD-02: XP is granted only by trusted backend validation.
- REWARD-03: Every reward event has a unique idempotency key.
- REWARD-04: Badge criteria are configurable and evaluated server-side.
- REWARD-05: UI shows why a reward was granted and the transaction/activity that earned it.
**Acceptance:** Retrying a request cannot duplicate XP; client-supplied XP values are ignored; transaction history reconciles with displayed total.

### PASSPORT — Adventure Passport
- PASS-01: Show earned destination stamps, completed tours, badges and XP summary.
- PASS-02: A stamp is created only after the destination's configured visit verification succeeds.
- PASS-03: Show visit date and verification method where appropriate.
- PASS-04: Provide empty and loading states.
**Acceptance:** Passport is derived from server records and updates after a valid completion; client cannot create a stamp directly.

### TIME — Time Traveller
- TIME-01: Display a sourced historical timeline for destinations with reviewed content.
- TIME-02: Show archival/current image comparison only where licensing and rights are recorded.
- TIME-03: Label reconstructions and illustrations as illustrative, not archival evidence.
- TIME-04: Display source, date/period and uncertainty note.
**Acceptance:** Every timeline event and archival asset has a source record; unsourced historical content cannot be published.

### ADMIN — Content management
- ADMIN-01: Editors can create and save drafts.
- ADMIN-02: Reviewers can approve, reject with reason, or request changes.
- ADMIN-03: Only approved records can be published.
- ADMIN-04: Edits to published content create an auditable version.
- ADMIN-05: Role checks are enforced by database policies and server functions.
**Acceptance:** An editor cannot publish without permission; every publish/reject action records actor, timestamp and affected record.

## 7. Content and data quality requirements

Each destination must have:
- Stable ID and canonical name.
- Marathi, English and Hindi names where verified.
- Category and geographic hierarchy.
- Coordinates, coordinate source and accuracy/verification status.
- Address and access point, where applicable.
- Historical/cultural description with claim-level sources.
- Visitor information with verification date.
- Media licence/permission and attribution.
- Accessibility and safety notes only when verified.
- Content owner, reviewer, status and version.

A place being listed on an official tourism page confirms its identity as a destination; it does not automatically verify its precise map pin, route, current opening hours or present access conditions.

## 8. Non-functional requirements

- NFR-01 Security: use Supabase RLS, least privilege and server-side validation; never expose service-role keys.
- NFR-02 Privacy: request location only when needed; explain purpose; avoid continuous tracking; define retention and deletion.
- NFR-03 Reliability: loading, retry, empty and error states for all network-dependent flows.
- NFR-04 Accessibility: keyboard access on web, semantic labels, sufficient contrast, scalable text and non-colour-only status cues.
- NFR-05 Performance: lazy-load media and map modules; avoid blocking initial content on geolocation.
- NFR-06 Internationalisation: all interface strings externalised; locale-aware dates/numbers; no text embedded in images.
- NFR-07 Auditability: source changes, approvals and reward transactions are traceable.
- NFR-08 Portability: keep business logic independent of map provider and mobile wrapper where practical.
- NFR-09 Backup: scheduled database backups and tested restore procedure before public pilot.
- NFR-10 Observability: capture application errors and key funnel events without collecting unnecessary personal location history.

## 9. Core data entities

cities, destination_categories, destinations, destination_translations, destination_sources, destination_media, destination_visitor_info, tours, tour_stops, tour_route_versions, missions, mission_translations, mission_attempts, mission_completions, quizzes, quiz_questions, quiz_options, quiz_attempts, xp_transactions, badge_definitions, user_badges, passport_stamps, user_profiles, content_reviews, audit_logs.

All primary entities use UUIDs. Store coordinates as PostGIS geography(Point, 4326) or a validated latitude/longitude pair with spatial index. Use explicit coordinate provenance.

## 10. MVP release gates

A feature is not “done” until:
1. Its acceptance criteria pass.
2. Empty, loading, error and permission-denied states exist.
3. Backend permissions and validation are tested.
4. Marathi, English and Hindi content behaviour is tested.
5. Mobile and desktop responsive behaviour is tested.
6. Relevant accessibility checks pass.
7. No fabricated destination facts, coordinates, timings or routes are present.
8. User-facing analytics and error logging respect privacy.

## 11. Product decisions requiring later evidence

- Map tile/routing provider and usage costs.
- Final geofence radii per site.
- Whether user-submitted photos are needed in the pilot.
- Exact XP curve and badge thresholds after playtesting.
- Native packaging and store distribution timing.
- Content licensing and archival-image permissions.
- Offline map/content caching scope.

These decisions must be resolved before the dependent feature is released, not guessed in the UI.
