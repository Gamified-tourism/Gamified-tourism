# FUNCTIONAL_REQUIREMENTS.md

# SANCHARA — Functional Requirements Specification

**Product:** SANCHARA — Explore Beyond the Obvious  
**Product Type:** Location-based tourism discovery, travel planning, social exploration and gamified adventure platform  
**Initial Launch Region:** Kolhapur District, Maharashtra, India  
**Platforms:** Android, iOS and Web-based Admin Dashboard  
**Document Type:** Functional Requirements Specification (FRS)  
**Status:** Product Design / Development Specification  
**Version:** 1.0

---

# 1. PURPOSE AND SCOPE

## 1.1 Purpose

This document defines the functional behaviour of SANCHARA.

It specifies what each application module must do, how users interact with the system, how the backend processes information, how administrators manage the platform and how the application responds to different conditions.

This document is intended for:

- UI/UX designers.
- Mobile application developers.
- Backend developers.
- Database developers.
- Game designers.
- QA and testing teams.
- Content administrators.
- Product managers.

## 1.2 Product definition

SANCHARA is a location-based tourism platform that combines destination discovery, affordable travel planning, interactive real-world missions, social exploration and a personal travel archive.

The application must allow users to:

1. Discover destinations throughout Kolhapur district.
2. Explore destinations through categories and maps.
3. Find nearby attractions and hidden places.
4. Generate and follow Discovery Circuits.
5. Plan individual and group trips.
6. Compare transport and accommodation options.
7. Participate in location-based missions.
8. Complete puzzles, clues and educational challenges.
9. Earn XP, achievements, badges and destination seals.
10. Connect with other explorers.
11. Create teams and participate in group adventures.
12. Record their travel experiences in the Explorer Passport.

## 1.3 Scope boundaries

The specification covers:

- Mobile application functionality.
- User account and profile management.
- Destination discovery.
- Geographic search and mapping.
- Discovery Circuits.
- Trip planning.
- Transport and accommodation discovery.
- Mission and gameplay functionality.
- Progression and rewards.
- Social networking.
- Explorer Passport.
- Notifications.
- Admin dashboard.
- Backend processing.
- Data validation.
- Security-related system behaviour.
- External integrations.

Actual third-party API access, provider agreements, legal permissions and deployment infrastructure are separate implementation dependencies.

---

# 2. SYSTEM USERS AND ROLES

## 2.1 Application user roles

| Role | Main responsibilities |
|---|---|
| Visitor / Tourist | Discover places and plan journeys |
| Local Explorer | Explore nearby and regional destinations |
| Family Explorer | Participate in family-friendly experiences |
| Solo Explorer | Complete independent adventures |
| Friends / Group Explorer | Participate in shared trips and missions |
| Expert Explorer | Complete advanced missions |
| Guided Explorer | Participate in guide-led experiences |
| Local Guide | Manage profile and guided experiences |
| Business Partner | Manage approved business listings |
| Content Contributor | Submit destination information and discoveries |

## 2.2 Administrative roles

| Role | Permissions |
|---|---|
| Super Administrator | Full platform control |
| Regional Administrator | Manage assigned geographic region |
| Destination Editor | Create and update destination content |
| Historical Researcher | Verify historical and cultural information |
| Mission Designer | Create and manage missions |
| Circuit Reviewer | Review and publish circuits |
| Transport Manager | Manage transport information |
| Accommodation Manager | Manage property listings |
| Partner Manager | Manage local businesses and partners |
| Community Moderator | Moderate users and social content |
| Customer Support | Handle user queries and complaints |
| Finance Manager | Manage payments, refunds and settlements |
| Analytics Viewer | View reports and platform performance |

## 2.3 Role-based access requirements

**FR-AUTH-001:** Every authenticated user must have a unique account identifier.

**FR-AUTH-002:** Administrative accounts must be separated from ordinary explorer accounts.

**FR-AUTH-003:** The system must enforce permissions on the backend, not only hide unavailable buttons in the frontend.

**FR-AUTH-004:** Administrators must only access modules and records authorised for their assigned role.

**FR-AUTH-005:** All sensitive administrative actions must be recorded in an audit log.

---

# 3. APPLICATION NAVIGATION AND INFORMATION ARCHITECTURE

## 3.1 Primary navigation

The mobile application must contain five primary navigation tabs.

| Tab | Main purpose |
|---|---|
| Discover | Explore destinations and experiences |
| Map | Geographic exploration |
| Trips | Itinerary and travel management |
| Social | Community and group exploration |
| Passport | Personal identity and achievements |

## 3.2 Navigation behaviour

**FR-NAV-001:** The five primary tabs must remain accessible from the main application interface.

**FR-NAV-002:** Selecting a tab must open its corresponding main screen.

**FR-NAV-003:** Navigating between tabs must not erase unsaved or completed user progress.

**FR-NAV-004:** The application must preserve the relevant navigation state when users return from a detail page.

**FR-NAV-005:** Back navigation must return users to the previous logical screen.

**FR-NAV-006:** Authentication-required features must redirect unauthenticated users to login and return them to the requested feature after successful authentication.

**FR-NAV-007:** Deep links must support opening supported destination, circuit, profile and mission pages.

**FR-NAV-008:** If a linked destination or item is unavailable, the system must display an appropriate unavailable or not-found screen.

---

# 4. USER REGISTRATION AND AUTHENTICATION

## 4.1 Splash screen

**Screen:** Splash Screen

Required elements:

- SANCHARA logo.
- Brand name.
- Tagline: Explore Beyond the Obvious.
- Loading indicator.
- Application version information where appropriate.

**FR-AUTH-010:** The application must display the splash screen when launched.

**FR-AUTH-011:** The system must check whether the user has an active authentication session.

**FR-AUTH-012:** An authenticated user must proceed to the main dashboard.

**FR-AUTH-013:** An unauthenticated user must proceed to onboarding or login.

**FR-AUTH-014:** If the application cannot reach the backend, it must display a suitable offline or connection error state.

## 4.2 Onboarding

**Screen:** Onboarding

Required elements:

- Product introduction.
- Destination discovery explanation.
- Interactive exploration explanation.
- Travel planning explanation.
- Social exploration explanation.
- Skip and Continue controls.

**FR-AUTH-020:** First-time users must be able to view the onboarding sequence.

**FR-AUTH-021:** Users must be able to skip non-mandatory onboarding screens.

**FR-AUTH-022:** Completed onboarding must not be repeatedly displayed unless the user restarts it through an available setting.

## 4.3 Language selection

Supported initial languages:

- Marathi.
- Hindi.
- English.

**FR-AUTH-030:** Users must be able to select their preferred language.

**FR-AUTH-031:** The application must store the selected language in the user's preferences.

**FR-AUTH-032:** The application must display available translated content in the selected language.

**FR-AUTH-033:** If a translation is unavailable, the application must display the approved fallback language and identify the content as untranslated where appropriate.

## 4.4 Registration

**Screen:** Create Account

Required fields:

- Full name.
- Username.
- Mobile number or email.
- Password where password-based authentication is used.
- Preferred language.
- Acceptance of applicable terms and privacy information.

Supported registration methods:

- Mobile number with OTP.
- Email verification.
- Approved third-party authentication, if implemented.

**FR-AUTH-040:** Users must be able to create an account using an available authentication method.

**FR-AUTH-041:** Mobile OTP verification must be completed before the mobile number is treated as verified.

**FR-AUTH-042:** Email verification must be completed before the email is treated as verified where required by the authentication policy.

**FR-AUTH-043:** The system must reject duplicate usernames and duplicate account identifiers.

**FR-AUTH-044:** The system must validate required registration fields.

**FR-AUTH-045:** The system must display meaningful validation errors.

**FR-AUTH-046:** Passwords must never be stored in plaintext.

**FR-AUTH-047:** Account creation must record the applicable consent and policy versions.

## 4.5 Login and account recovery

**Screen:** Login

Actions:

- Login with phone and OTP.
- Login with email and password.
- Approved social login.
- Forgot password.
- Resend OTP.
- Logout.

**FR-AUTH-050:** The system must authenticate users using their registered credentials.

**FR-AUTH-051:** Incorrect credentials must produce a clear error message without exposing sensitive account information.

**FR-AUTH-052:** OTP requests must have expiry and retry limits.

**FR-AUTH-053:** Users must be able to recover access through a verified recovery method.

**FR-AUTH-054:** Logout must invalidate the active session or refresh-token mechanism.

**FR-AUTH-055:** Expired sessions must require reauthentication.

## 4.6 User account deletion

**FR-AUTH-060:** Users must be able to request account deletion.

**FR-AUTH-061:** The application must explain the consequences of deletion.

**FR-AUTH-062:** The system must process deletion requests according to the applicable retention and legal requirements.

**FR-AUTH-063:** The system must prevent further use of a deleted or deactivated account.

---

# 5. USER PROFILE AND EXPLORER IDENTITY

## 5.1 Profile creation

**Screen:** Create Explorer Profile

Fields:

- Username.
- Display name.
- Profile photograph or avatar.
- Short biography.
- Interests.
- Preferred language.
- Home region, optional.
- Privacy preferences.

**FR-PRO-001:** Every explorer must have a profile linked to their account.

**FR-PRO-002:** Users must be able to edit their profile information.

**FR-PRO-003:** The system must validate username uniqueness.

**FR-PRO-004:** Users must be able to select an avatar or upload an approved profile image.

**FR-PRO-005:** Users must be able to update their interests.

## 5.2 Profile display

The profile must display:

- Profile image.
- Username.
- Biography.
- Explorer level.
- Total XP.
- Badges.
- Destination seals.
- Explored destinations.
- Public Chronicle entries.
- Followers and following.
- Clubs and teams.

**FR-PRO-010:** The profile must display current progression information.

**FR-PRO-011:** Users must be able to control which profile information is public.

**FR-PRO-012:** Private profile information must not be visible to unauthorised users.

**FR-PRO-013:** Users must be able to view their own profile and permitted public profiles.

---

# 6. DISCOVER MODULE

## 6.1 Discover dashboard

**Screen:** Discover Home

Required components:

1. Search bar.
2. Featured destinations.
3. Explore Kolhapur section.
4. Tourism categories.
5. Discovery Circuits.
6. Hidden gems.
7. Recommended experiences.
8. Active missions.
9. Seasonal events.
10. Recently viewed destinations.

**FR-DISC-001:** The dashboard must load published destination and experience content.

**FR-DISC-002:** Featured content must be selected through approved administrative settings or recommendation rules.

**FR-DISC-003:** Users must be able to open a destination by selecting its card.

**FR-DISC-004:** Users must be able to open a circuit from its featured card.

**FR-DISC-005:** The system must support personalised recommendations based on declared interests and permitted activity data.

**FR-DISC-006:** Sponsored placements, if introduced, must be clearly labelled.

## 6.2 Destination categories

The initial category structure must support:

1. History and Heritage.
2. Nature and Scenic Beauty.
3. Religious and Spiritual.
4. Food and Culinary Trails.
5. Shopping, Markets and Local Products.
6. Sports and Local Traditions.
7. Arts, Culture and Festivals.
8. Museums, Learning and Education.
9. Wildlife and Eco-Discovery.
10. Adventure and Outdoor Experiences.
11. Village Life, Agriculture and Rural Experiences.
12. Family, Leisure and Entertainment.

**FR-DISC-010:** Users must be able to browse destinations by category.

**FR-DISC-011:** A destination may belong to multiple categories.

**FR-DISC-012:** Category pages must display published destinations relevant to the selected category.

**FR-DISC-013:** Empty categories must display an appropriate empty state.

## 6.3 Search

**Screen:** Search Results

Search must support:

- Destination names.
- Local names.
- Villages and towns.
- Talukas.
- Categories.
- Circuits.
- Food experiences.
- Events.
- Businesses.
- Guides, where available.

**FR-DISC-020:** Users must be able to enter a search query.

**FR-DISC-021:** The system must return matching published records.

**FR-DISC-022:** Search results must support relevant sorting and filtering.

**FR-DISC-023:** The system must handle spelling variations and supported local-language terms where search data is available.

**FR-DISC-024:** Search results must distinguish destinations, circuits, businesses and experiences.

**FR-DISC-025:** The system must display a no-results state when no suitable record is found.

## 6.4 Filters

Supported filters:

- Category.
- Taluka.
- Destination type.
- Distance.
- Entry fee.
- Free-entry destinations.
- Family suitability.
- Accessibility.
- Open or closed status, only when reliable information is available.
- Adventure difficulty.
- Estimated visit duration.

**FR-DISC-030:** Users must be able to apply multiple compatible filters.

**FR-DISC-031:** The system must update results based on selected filters.

**FR-DISC-032:** Users must be able to clear individual filters or reset all filters.

**FR-DISC-033:** Unavailable or unverified filter data must not be represented as confirmed information.

## 6.5 Destination details

**Screen:** Destination Details

Required information:

- Official name.
- Local name.
- Images.
- Description.
- Historical, cultural or natural story.
- Category.
- Coordinates.
- Address.
- Taluka and district.
- Opening hours.
- Entry fee.
- Visit duration.
- Accessibility.
- Facilities.
- Transport access.
- Nearby destinations.
- Available missions.
- Available circuits.
- Safety information.
- Verification status.
- Last-checked date.

Actions:

- View on map.
- Save destination.
- Share destination.
- Start mission.
- Add to trip.
- View nearby places.
- View available experiences.
- Report incorrect information.

**FR-DISC-040:** The destination page must display published information.

**FR-DISC-041:** The page must display the destination's verification status.

**FR-DISC-042:** Users must be able to save and unsave destinations.

**FR-DISC-043:** Users must be able to add a destination to an existing or new trip.

**FR-DISC-044:** Users must be able to start an available mission from its destination page.

**FR-DISC-045:** Temporarily closed or restricted destinations must display the relevant warning.

**FR-DISC-046:** The system must not present unverified opening hours, prices or availability as live confirmed information.

**FR-DISC-047:** Users must be able to report inaccurate destination information.

## 6.6 Nearby discovery

**FR-DISC-050:** Users may enable location access to discover nearby destinations.

**FR-DISC-051:** The system must request location permission contextually.

**FR-DISC-052:** If permission is denied, users must still be able to search by manually selecting a location.

**FR-DISC-053:** Nearby results must be ordered using geographic distance and applicable relevance rules.

**FR-DISC-054:** The system must not require continuous background location access for ordinary discovery.

---

# 7. MAP MODULE

## 7.1 Interactive map

**Screen:** Explore Map

Required map layers:

- Destinations.
- Heritage places.
- Nature destinations.
- Food locations.
- Shopping and craft locations.
- Discovery Circuits.
- Transport points, where available.
- Accommodation, where available.
- Saved places.

**FR-MAP-001:** The map must display published geographic records.

**FR-MAP-002:** Users must be able to zoom and pan.

**FR-MAP-003:** Users must be able to enable and disable supported map layers.

**FR-MAP-004:** Selecting a map marker must display a destination preview.

**FR-MAP-005:** Selecting a destination preview must open its detail page.

**FR-MAP-006:** The map must support user-location display only after appropriate permission.

**FR-MAP-007:** If map tiles or geographic services are unavailable, the application must display an error or fallback state.

## 7.2 Route display

**FR-MAP-010:** The system must display supported routes between selected points.

**FR-MAP-011:** Routes must use the selected transport mode when supported.

**FR-MAP-012:** Route estimates must be identified as estimates unless confirmed by a live provider.

**FR-MAP-013:** The system must distinguish walking, cycling and driving routes where supported.

**FR-MAP-014:** The system must not invent road access or routing through restricted locations.

## 7.3 Saved places

**FR-MAP-020:** Users must be able to view saved places on the map.

**FR-MAP-021:** Users must be able to open a saved destination from the map.

**FR-MAP-022:** Removing a saved place must update the user's saved-place list.

---

# 8. SANCHARA DISCOVERY CIRCUITS

## 8.1 Circuit discovery

**Screen:** Discovery Circuits

Circuit categories:

- Heritage Circuit.
- Spiritual and Cultural Circuit.
- Food Discovery Circuit.
- Nature and Scenic Circuit.
- Shopping and Craft Circuit.
- Family Leisure Circuit.
- Full-Day Adventure Circuit.
- Multi-Day District Expedition.

**FR-CIR-001:** Users must be able to browse published circuits.

**FR-CIR-002:** Each circuit must have a title, description, map, stops and estimated duration.

**FR-CIR-003:** Each circuit must display its recommended transport, difficulty and estimated cost where data is available.

**FR-CIR-004:** Users must be able to view circuit stops in their intended order.

## 8.2 Circuit recommendation

User inputs:

- Starting point.
- Available time.
- Interests.
- Budget.
- Transport preference.
- Number of travellers.
- Group type.
- Difficulty preference.
- Accessibility requirements.

**FR-CIR-010:** Users must be able to request recommended circuits using the available inputs.

**FR-CIR-011:** The recommendation engine must consider route distance and duration.

**FR-CIR-012:** The recommendation engine must consider opening hours and known restrictions.

**FR-CIR-013:** The recommendation engine must consider budget, transport and user interests.

**FR-CIR-014:** The system must identify missing or unverified data that affects recommendations.

**FR-CIR-015:** The system must not recommend a destination known to be inaccessible or restricted for the intended visit.

**FR-CIR-016:** The system must explain the main reasons for a recommendation where practical.

## 8.3 Circuit execution

**Screen:** Circuit Details / Start Circuit

Actions:

- Start circuit.
- View route.
- View stop details.
- Navigate to next stop.
- Skip stop.
- Pause circuit.
- Resume circuit.
- End circuit.
- View completion summary.

**FR-CIR-020:** Users must be able to start a circuit.

**FR-CIR-021:** Starting a circuit must create a user-specific circuit progress record.

**FR-CIR-022:** The system must track completed, skipped and pending stops.

**FR-CIR-023:** Users must be able to pause and resume a circuit.

**FR-CIR-024:** Skipping a stop must not automatically award completion rewards for that stop.

**FR-CIR-025:** Circuit completion must follow the configured completion rules.

**FR-CIR-026:** The system must preserve completed mission and exploration progress if a circuit is changed or abandoned.

**FR-CIR-027:** The completion screen must display completed stops and earned rewards.

---

# 9. TRIP PLANNER — MY SANCHARA JOURNEY

## 9.1 Create a trip

**Screen:** Create Trip

Required inputs:

- Trip name.
- Starting location.
- Destination or region.
- Travel date.
- Duration.
- Number of travellers.
- Group type.
- Interests.
- Budget.
- Transport preference.
- Accommodation preference.
- Accessibility requirements.

**FR-TRIP-001:** Users must be able to create a trip.

**FR-TRIP-002:** The system must validate mandatory trip information.

**FR-TRIP-003:** The system must save the trip to the user's account.

**FR-TRIP-004:** Users must be able to edit trip details.

**FR-TRIP-005:** Users must be able to delete or archive their own trips.

## 9.2 Itinerary builder

**Screen:** Itinerary Builder

Required functions:

- Add destination.
- Remove destination.
- Reorder stops.
- Add visit duration.
- Add travel leg.
- Add food break.
- Add accommodation.
- Add activity.
- Add personal notes.
- View itinerary map.

**FR-TRIP-010:** Users must be able to add destinations to an itinerary.

**FR-TRIP-011:** Users must be able to reorder itinerary stops.

**FR-TRIP-012:** The system must calculate estimated travel time where routing data is available.

**FR-TRIP-013:** The system must display estimated visit duration separately from travel duration.

**FR-TRIP-014:** Users must be able to manually override suggested itinerary arrangements.

**FR-TRIP-015:** The system must warn users about scheduling conflicts where they can be identified.

## 9.3 Budget calculator

Cost categories:

- Transport.
- Accommodation.
- Food.
- Entry fees.
- Activities.
- Other expenses.

**FR-TRIP-020:** The system must calculate total estimated trip cost.

**FR-TRIP-021:** The system must calculate approximate per-person cost.

**FR-TRIP-022:** Users must be able to add and edit expenses.

**FR-TRIP-023:** Users must be able to identify shared and individual expenses.

**FR-TRIP-024:** Estimated expenses must be distinguished from confirmed expenses.

**FR-TRIP-025:** Unpriced items must not be treated as zero-cost confirmed items.

## 9.4 Group trip planning

**FR-TRIP-030:** Trip owners must be able to invite other registered users.

**FR-TRIP-031:** Invited users must be able to accept or decline invitations.

**FR-TRIP-032:** Trip members must be able to view permitted itinerary information.

**FR-TRIP-033:** Authorised group members must be able to suggest itinerary stops.

**FR-TRIP-034:** The group must be able to vote on proposed stops.

**FR-TRIP-035:** The trip owner or authorised editor must be able to finalise itinerary changes.

**FR-TRIP-036:** The system must record relevant group changes.

## 9.5 Dynamic replanning

**FR-TRIP-040:** The system must support itinerary recalculation when a stop becomes unavailable.

**FR-TRIP-041:** The system must be able to suggest alternatives for supported changes such as closure, weather warnings or transport disruption.

**FR-TRIP-042:** The system must recalculate affected time and cost estimates.

**FR-TRIP-043:** Users must approve changes that affect confirmed bookings.

**FR-TRIP-044:** Existing completed mission progress must remain saved after itinerary changes.

---

# 10. TRANSPORT DISCOVERY

## 10.1 Transport search

Supported transport categories:

- MSRTC / ST bus.
- Train.
- Cab.
- Local transport.
- Walking.
- Cycling.

**Screen:** Transport Search

Inputs:

- Origin.
- Destination.
- Travel date.
- Departure preference.
- Number of travellers.
- Transport type.

**FR-TRANS-001:** Users must be able to search for supported transport options.

**FR-TRANS-002:** The system must display available transport information from authorised providers or verified directories.

**FR-TRANS-003:** The system must identify whether a result is live, cached, estimated or manually verified.

**FR-TRANS-004:** Users must be able to compare available options where comparable data exists.

**FR-TRANS-005:** The system must display provider and source information.

## 10.2 ST bus information

**FR-TRANS-010:** The application must support an ST route directory.

**FR-TRANS-011:** Users must be able to search between supported locations.

**FR-TRANS-012:** The system must display available route, stop and timetable information.

**FR-TRANS-013:** Timetable information must display its verification or last-updated status.

**FR-TRANS-014:** The application must not present manually collected timetable information as real-time confirmation.

**FR-TRANS-015:** Ticket booking must use an authorised booking channel where available.

## 10.3 Cab discovery and booking

**FR-TRANS-020:** Users must be able to view participating cab providers.

**FR-TRANS-021:** Users must be able to request a cab quote where supported.

**FR-TRANS-022:** The system must display the quote, provider and applicable conditions.

**FR-TRANS-023:** Users must be able to proceed to an authorised booking flow.

**FR-TRANS-024:** A booking must not be marked confirmed until the provider confirms it.

**FR-TRANS-025:** The system must store provider references and booking status updates.

**FR-TRANS-026:** Users must be able to view their booking history.

---

# 11. ACCOMMODATION DISCOVERY

## 11.1 Property search

Supported property categories:

- Hotels.
- Resorts.
- Homestays.
- Guesthouses.
- Hostels.
- Farm stays.
- Lodges.
- Authorised short-term rentals.

**Screen:** Stay Search

Inputs:

- Destination.
- Check-in date.
- Check-out date.
- Adults.
- Children.
- Rooms.
- Property type.
- Budget.
- Amenities.

**FR-STAY-001:** Users must be able to search accommodation listings.

**FR-STAY-002:** The system must support filtering by property type, price and available amenities.

**FR-STAY-003:** Results must display location and distance where available.

**FR-STAY-004:** Results must distinguish directory listings from live availability.

## 11.2 Property details

Property information:

- Name.
- Type.
- Location.
- Images.
- Price.
- Amenities.
- Capacity.
- Accessibility.
- Reviews.
- Cancellation policy.
- Provider.
- Verification status.

**FR-STAY-010:** Users must be able to open a property details page.

**FR-STAY-011:** Users must be able to view available property information and booking conditions.

**FR-STAY-012:** The system must identify the booking provider.

**FR-STAY-013:** The system must not invent room availability or final prices.

## 11.3 Accommodation booking

**FR-STAY-020:** Users must be able to check availability through an authorised provider.

**FR-STAY-021:** Users must be able to review the final quote and booking conditions.

**FR-STAY-022:** Users must be able to proceed to an authorised booking flow.

**FR-STAY-023:** The system must store booking references and status updates.

**FR-STAY-024:** Payment success alone must not be treated as accommodation booking confirmation.

**FR-STAY-025:** Cancellation and refund information must be displayed according to the provider's confirmed policy.

---

# 12. GAME ENGINE — SANCHARA OPEN-WORLD EXPLORER

## 12.1 Core gameplay

The main gameplay loop is:

1. Discover a destination.
2. Select a journey.
3. Prepare the trip.
4. Explore the real location.
5. Investigate clues and complete tasks.
6. Connect with other explorers.
7. Preserve discoveries in the Passport.

**FR-GAME-001:** The game engine must support missions linked to real destinations.

**FR-GAME-002:** Missions must be available only when their published status and access conditions permit participation.

**FR-GAME-003:** Users must be able to play supported missions independently.

**FR-GAME-004:** Missions must support Family and Expert difficulty modes where configured.

**FR-GAME-005:** The game must preserve player progress when the user exits or pauses an adventure.

## 12.2 Mission categories

The system must support:

1. Observation missions.
2. Historical investigation.
3. Visual clue discovery.
4. Riddles and puzzles.
5. Timeline reconstruction.
6. Map and route challenges.
7. Nature identification.
8. Cultural discovery.
9. Food exploration.
10. Artisan interaction.
11. Photography and creative challenges.
12. Team missions.
13. Seasonal quests.
14. Community discovery challenges.

## 12.3 Mission information structure

Every mission must contain:

- Mission ID.
- Title.
- Destination.
- Chapter.
- Narrative introduction.
- Learning objectives.
- Difficulty.
- Estimated duration.
- Safety instructions.
- Required materials or permissions.
- Mission steps.
- Clues.
- Questions and answer rules.
- Hints.
- Evidence requirements.
- Completion criteria.
- XP and rewards.
- Accessibility alternatives.
- Historical or factual references.
- Version.
- Approval status.

**FR-GAME-010:** The mission engine must load the correct published mission version.

**FR-GAME-011:** Users must be able to view the mission briefing before starting.

**FR-GAME-012:** The briefing must display difficulty, duration, destination and safety information.

**FR-GAME-013:** Users must be able to start a mission.

**FR-GAME-014:** Starting a mission must create a mission attempt linked to the user and mission version.

**FR-GAME-015:** The system must track the user's current mission step.

**FR-GAME-016:** Users must be able to pause and resume supported missions.

**FR-GAME-017:** Users must be able to abandon a mission without losing previously earned rewards.

## 12.4 Mission gameplay screen

Required elements:

- Mission title.
- Current chapter.
- Progress indicator.
- Narrative content.
- Current task.
- Clue or visual material.
- Answer controls.
- Hint button.
- Safety information.
- Pause or exit control.

**FR-GAME-020:** The screen must display the current mission task.

**FR-GAME-021:** The system must accept only supported answer formats.

**FR-GAME-022:** The system must validate submitted answers against the active mission version.

**FR-GAME-023:** Incorrect answers must display appropriate feedback.

**FR-GAME-024:** Correct answers must unlock the next configured step.

**FR-GAME-025:** The system must save progress after each successfully completed step.

## 12.5 Mission task types

The mission engine must support configurable task types:

| Task type | Expected interaction |
|---|---|
| Multiple choice | Select one or more configured answers |
| Text answer | Enter a text response |
| Riddle | Solve a configured puzzle |
| Image clue | Examine an image and respond |
| Observation | Identify an approved visible feature |
| Timeline | Arrange events in the correct order |
| Map challenge | Identify or select a permitted map location |
| Quiz | Answer educational questions |
| Photography | Submit an approved photograph |
| Evidence submission | Submit configured evidence |
| Team task | Submit a shared group response |
| Information task | Read or listen to approved content |

**FR-GAME-030:** Each mission step must define its task type and validation method.

**FR-GAME-031:** The system must validate required fields before accepting a submission.

**FR-GAME-032:** The system must prevent users from completing steps that have not been unlocked.

**FR-GAME-033:** The system must record submitted answers and their validation outcomes.

## 12.6 Mission completion rules

A mission is completed only when all mandatory completion conditions configured for that mission have been satisfied.

Possible conditions include:

- Required mission steps completed.
- Required questions answered correctly or accepted under configured rules.
- Required evidence submitted and approved.
- Required destination visit validated, if applicable.
- Required team submission accepted, if applicable.

**FR-GAME-040:** The backend must determine final mission completion.

**FR-GAME-041:** A client-side success message alone must not grant mission completion.

**FR-GAME-042:** Duplicate completion requests must not create duplicate rewards.

**FR-GAME-043:** The system must record the completion timestamp.

**FR-GAME-044:** The system must store the mission version used for completion.

**FR-GAME-045:** The system must generate a mission result after successful completion.

**FR-GAME-046:** If a mission requires manual evidence review, it must remain pending until approved.

**FR-GAME-047:** If a destination becomes restricted during an active mission, the system must pause or terminate the affected location-dependent step and provide a safe alternative where available.

## 12.7 Progressive hints

Three progressive hint levels:

- Hint 1: Gentle direction.
- Hint 2: Relevant contextual information.
- Hint 3: More direct guidance.

**FR-GAME-050:** Users must be able to request available hints.

**FR-GAME-051:** The system must reveal hints in their configured order.

**FR-GAME-052:** The system must record hint usage.

**FR-GAME-053:** Hint usage may affect mastery scoring if the mission configuration specifies it.

**FR-GAME-054:** Hints must not permanently prevent mission completion.

## 12.8 Family and Expert modes

| Feature | Family Mode | Expert Mode |
|---|---|---|
| Clues | Guided | More subtle |
| Hints | More available | Limited |
| Historical depth | Accessible | Detailed |
| Puzzle difficulty | Moderate | Challenging |
| Navigation | Clear directions | More interpretation |
| Learning | Core facts | Deeper investigation |

**FR-GAME-060:** Users must be able to select an available difficulty mode before starting a mission.

**FR-GAME-061:** Each mode must load its configured tasks and hints.

**FR-GAME-062:** Changing difficulty must not erase already saved general player progress.

**FR-GAME-063:** Difficulty-specific rewards must follow the published mission configuration.

## 12.9 Location-based validation

**FR-GAME-070:** A mission may require geographic validation when its design requires an actual destination visit.

**FR-GAME-071:** The system must request location permission only when required.

**FR-GAME-072:** Geographic validation must use server-configured permitted areas and tolerance rules.

**FR-GAME-073:** GPS readings must be treated as potentially inaccurate.

**FR-GAME-074:** The system must not require a user to approach dangerous edges, restricted structures or unsafe terrain to validate a mission.

**FR-GAME-075:** Missions must provide a digital alternative where an approved alternative is configured.

**FR-GAME-076:** A simple GPS check-in must not automatically qualify as a meaningful mission completion unless explicitly configured as one component of a larger mission.

## 12.10 Mission evidence and anti-cheat

**FR-GAME-080:** Evidence submissions must be associated with a user, mission, step and attempt.

**FR-GAME-081:** The system must validate evidence format and size.

**FR-GAME-082:** Evidence requiring human review must enter a pending-review state.

**FR-GAME-083:** The system must prevent repeated submissions from generating duplicate rewards.

**FR-GAME-084:** The backend must apply reward eligibility and duplicate detection rules.

**FR-GAME-085:** Suspicious activity must be flagged for review rather than automatically treated as proven fraud.

---

# 13. FLAGSHIP ADVENTURE — PANHALA: THE LOST CHRONICLES OF PANHALA

## 13.1 Adventure structure

The flagship adventure must support seven chapters:

1. Arrival at the Fortress.
2. Defenders of the Fort.
3. The Secret of Survival.
4. The People Behind the Walls.
5. Forgotten Architecture.
6. Taste of Panhala.
7. The Final Chronicle.

**FR-PAN-001:** Users must be able to view the adventure introduction.

**FR-PAN-002:** Users must be able to view available chapters.

**FR-PAN-003:** Chapters must display their missions and completion status.

**FR-PAN-004:** The system must unlock chapters according to configured progression rules.

**FR-PAN-005:** The system must preserve completed chapter records.

## 13.2 Mission concepts

The initial mission library must support:

- Gatekeeper's Secret.
- Mystery of the Hidden Well.
- Survival Code.
- Escape Enigma.
- Palace of Secrets.
- Forgotten Court.
- Symbols in Stone.
- Taste of Panhala.
- Final Chronicle.

**FR-PAN-010:** Each mission must have approved historical and educational content.

**FR-PAN-011:** Verified facts, scholarly interpretations, local traditions and fictional narrative elements must be distinguishable.

**FR-PAN-012:** Mission content must be reviewed before publication.

**FR-PAN-013:** Restricted or unsafe areas must never be mandatory mission locations.

## 13.3 Final Chronicle

**FR-PAN-020:** The final chapter must evaluate configured discoveries from earlier chapters.

**FR-PAN-021:** The system must check the required chapter and mission completion conditions.

**FR-PAN-022:** Successful completion must create a final adventure record.

**FR-PAN-023:** The final record must be eligible for a configured achievement and Passport entry.

---

# 14. ADDITIONAL DESTINATION EXPERIENCES

The mission engine must support separate regional experience packs.

Initial examples:

| Experience | Theme |
|---|---|
| Rankala — Mystery of the Living Lake | Ecology and urban history |
| Secret of the Kolhapuri Kitchen | Food and culinary traditions |
| Gujari — Jewellery Detective | Jewellery and local trade |
| The Artisan's Secret | Kolhapuri chappal craft |
| Radhanagari — Guardians of the Forest | Biodiversity and conservation |
| Village Life — From Sugarcane to Jaggery | Agriculture and rural livelihoods |

**FR-EXP-001:** Each experience must be linked to one or more approved destinations.

**FR-EXP-002:** Experiences must use the standard mission structure.

**FR-EXP-003:** Sensitive wildlife information must not be exposed.

**FR-EXP-004:** Wildlife experiences must not encourage feeding, touching, chasing or disturbing animals.

**FR-EXP-005:** Rural and artisan experiences must require participating host consent and approved arrangements.

---

# 15. SOLO AND GUIDED EXPLORATION

## 15.1 Solo Explorer

**FR-SOLO-001:** Users must be able to complete supported missions independently.

**FR-SOLO-002:** Solo missions must provide the configured instructions, clues and hints.

**FR-SOLO-003:** Offline mission content must be available where downloaded and supported.

**FR-SOLO-004:** Safety instructions must remain accessible during the mission.

**FR-SOLO-005:** Users must be able to pause or abandon an adventure.

## 15.2 Guided Explorer

**FR-GUIDE-001:** Users must be able to browse approved guide profiles.

**FR-GUIDE-002:** Guide profiles must display verified credentials where applicable.

**FR-GUIDE-003:** Users must be able to view language, experience, availability, pricing and group capacity where supplied.

**FR-GUIDE-004:** Users must be able to submit a booking request where booking is enabled.

**FR-GUIDE-005:** Guide bookings must follow the configured confirmation and cancellation workflow.

## 15.3 Hybrid Guide Mode

**FR-GUIDE-010:** An authorised guide must be able to participate in supported missions.

**FR-GUIDE-011:** The guide must be able to access approved chapter information.

**FR-GUIDE-012:** The system must record a guided experience when its configured completion rules are satisfied.

---

# 16. SOCIAL PLATFORM — SANCHARA CONNECT

## 16.1 Find friends

**Screen:** Find Explorers

Functions:

- Search username.
- QR profile sharing.
- Invite link.
- Suggested explorers.
- Follow and unfollow.
- Friend request controls where configured.

**FR-SOC-001:** Users must be able to search for public explorer profiles.

**FR-SOC-002:** Users must be able to follow and unfollow other users.

**FR-SOC-003:** The system must prevent duplicate follow relationships.

**FR-SOC-004:** Users must be able to block another user.

**FR-SOC-005:** Blocked users must not be able to interact through restricted social features.

## 16.2 Activity feed

Supported post types:

- Destination discoveries.
- Adventure completion.
- Photos.
- Travel stories.
- Food discoveries.
- Cultural experiences.
- Mission achievements.
- Trip highlights.
- Reviews and recommendations.

**FR-SOC-010:** Users must be able to create a post.

**FR-SOC-011:** Users must be able to attach permitted media.

**FR-SOC-012:** Users must be able to edit or delete their own posts.

**FR-SOC-013:** Users must be able to like or react to posts.

**FR-SOC-014:** Users must be able to comment on permitted posts.

**FR-SOC-015:** Users must be able to save or bookmark posts.

**FR-SOC-016:** Users must be able to share supported posts.

**FR-SOC-017:** Users must be able to report inappropriate posts.

**FR-SOC-018:** The feed must respect account privacy, blocking and moderation settings.

## 16.3 Social map

**FR-SOC-020:** The application may display public explorer activity and community-recommended places.

**FR-SOC-021:** Precise live location must not be displayed by default.

**FR-SOC-022:** Users must explicitly enable live-location sharing.

**FR-SOC-023:** Location sharing must allow selection of authorised recipients.

**FR-SOC-024:** Location sharing must be time-limited.

**FR-SOC-025:** Users must be able to stop sharing immediately.

## 16.4 Teams

**FR-SOC-030:** Users must be able to create a team.

**FR-SOC-031:** Team creators must be able to invite members.

**FR-SOC-032:** Team members must be able to view shared adventure progress according to permissions.

**FR-SOC-033:** Teams must support mission roles where configured.

**FR-SOC-034:** Teams must be able to submit shared evidence for supported missions.

**FR-SOC-035:** Team rewards must follow configured eligibility rules.

## 16.5 Clubs

**FR-SOC-040:** Users must be able to browse available clubs.

**FR-SOC-041:** Clubs must support public or private membership.

**FR-SOC-042:** Club organisers must be able to manage membership.

**FR-SOC-043:** Clubs must support posts and scheduled events.

**FR-SOC-044:** Clubs must support configured group challenges.

## 16.6 Leaderboards

Supported leaderboards:

- Explorer of the Week.
- Heritage Explorer.
- Nature Champion.
- Food Explorer.
- Team Explorer.
- District Explorer.
- Seasonal Explorer.

**FR-SOC-050:** The system must calculate rankings from eligible validated activities.

**FR-SOC-051:** Leaderboards must use published scoring rules.

**FR-SOC-052:** Paid bookings and expenditure must not increase exploration rankings.

**FR-SOC-053:** The system must exclude disqualified or invalid activity from scoring.

---

# 17. GAME ECONOMY AND EXPLORER PROGRESSION

## 17.1 XP system

XP recognises meaningful exploration, learning and verified participation.

Proposed initial XP values:

| Activity | XP |
|---|---:|
| Basic mission | 30 |
| Standard mission | 60 |
| Advanced mission | 100 |
| Story chapter | 150 |
| Circuit completion | 120 |
| Quiz activity | 10 |
| Cultural experience | 40 |
| Nature observation | 30 |
| Team challenge | 50 |
| Approved community discovery | 50 |
| Seasonal challenge | 75–150 |

These values are initial design parameters and must remain configurable.

**FR-REW-001:** XP must be calculated and awarded by the backend.

**FR-REW-002:** Every XP award must have a transaction record.

**FR-REW-003:** Duplicate reward transactions must be prevented.

**FR-REW-004:** Spending money, booking a hotel or booking a cab must not independently generate exploration XP.

**FR-REW-005:** The system must display the user's current XP and progression.

## 17.2 Explorer levels

Proposed cumulative XP thresholds:

| Level | Explorer title | Cumulative XP |
|---:|---|---:|
| 1 | Curious Visitor | 0 |
| 2 | Local Discoverer | 100 |
| 3 | Pathfinder | 300 |
| 4 | Circuit Explorer | 650 |
| 5 | Story Investigator | 1,100 |
| 6 | Cultural Explorer | 1,700 |
| 7 | Nature Observer | 2,500 |
| 8 | District Explorer | 3,500 |
| 9 | Master Discoverer | 4,800 |
| 10 | SANCHARA Grand Explorer | 6,500 |

**FR-REW-010:** The system must calculate the current level from cumulative eligible XP.

**FR-REW-011:** The system must update the explorer title when a threshold is reached.

**FR-REW-012:** The system must display progress towards the next level.

## 17.3 Coins

Coins are separate from XP and represent a non-cash reward balance.

Proposed earning values:

| Activity | Coins |
|---|---:|
| Verified destination discovery | 5 |
| Completed standard mission | 10 |
| Completed circuit | 15 |
| Approved community contribution | 10 |
| Team challenge | 10 |
| Seasonal challenge | 10–25 |

**FR-REW-020:** Coins must be maintained separately from XP.

**FR-REW-021:** Coin awards must be recorded in an auditable transaction ledger.

**FR-REW-022:** Coins must not be transferable between users in the initial release.

**FR-REW-023:** Coins must not be purchasable in the initial release unless a later approved business and compliance decision changes this rule.

**FR-REW-024:** The system must prevent negative balances caused by duplicate or concurrent redemption requests.

## 17.4 Redemption marketplace

Proposed initial redemption catalogue:

| Reward | Indicative coin cost |
|---|---:|
| Profile theme | 50 |
| Avatar | 75 |
| Digital collection | 100 |
| Passport frame | 150 |
| Partner voucher | 200 |
| Seasonal collection | 250 |

**FR-REW-030:** Users must be able to browse available rewards.

**FR-REW-031:** The system must check the coin balance before redemption.

**FR-REW-032:** A successful redemption must deduct the configured coin amount exactly once.

**FR-REW-033:** A failed redemption must not deduct coins.

**FR-REW-034:** Partner vouchers must follow their own validity and redemption conditions.

## 17.5 Badges and destination seals

Initial badge examples:

- Fort Detective.
- Forest Guardian.
- Taste Explorer.
- Culture Keeper.
- Artisan Supporter.
- Heritage Researcher.
- District Pathfinder.
- Team Explorer.

**FR-REW-040:** The system must award badges according to configured achievement conditions.

**FR-REW-041:** Users must be able to view earned and locked badges.

**FR-REW-042:** Destination seals must be awarded only after the configured destination experience is completed.

**FR-REW-043:** Users must be able to view their destination seals in the Passport.

## 17.6 Challenges and streaks

**FR-REW-050:** The system must support daily, weekly and seasonal challenges.

**FR-REW-051:** Challenges must have defined start and end dates.

**FR-REW-052:** Challenge completion must follow published rules.

**FR-REW-053:** Repeated activities must follow configurable reward limits.

**FR-REW-054:** Streaks must not penalise users for taking breaks or travelling less frequently.

## 17.7 Economy balancing

Proposed initial daily caps:

- 300 XP from repeatable daily activities.
- 100 Coins from repeatable daily activities.

These are pilot values, not permanent limits.

**FR-REW-060:** Administrators must be able to configure eligible reward values and caps.

**FR-REW-061:** Reward changes must be versioned.

**FR-REW-062:** The system must maintain historical transaction records after reward configuration changes.

---

# 18. EXPLORER PASSPORT AND CHRONICLE

## 18.1 Passport

**Screen:** My Passport

Required sections:

- Explorer profile.
- Level and XP.
- Badges.
- Destination seals.
- Explored places.
- Completed missions.
- Collections.
- Chronicle.
- Reward balance.

**FR-PASS-001:** The Passport must display the user's validated exploration records.

**FR-PASS-002:** Users must be able to open their badges and destination seals.

**FR-PASS-003:** Users must be able to view their completed missions.

**FR-PASS-004:** The Passport must preserve historical achievement records.

**FR-PASS-005:** Users must be able to control which Passport entries are public.

## 18.2 Chronicle

Chronicle entries may contain:

- Destination.
- Mission.
- Discovery.
- Historical learning.
- Nature observation.
- Cultural experience.
- Food discovery.
- Photograph.
- Personal note.
- Date.

**FR-PASS-010:** The system must create Chronicle entries for configured completed experiences.

**FR-PASS-011:** Users must be able to add personal notes.

**FR-PASS-012:** Users must be able to attach permitted photographs.

**FR-PASS-013:** Users must be able to edit or delete personal notes.

**FR-PASS-014:** Users must be able to keep Chronicle entries private or share selected entries.

---

# 19. NOTIFICATIONS AND COMMUNICATION

## 19.1 Notification types

The system must support:

- OTP and authentication notifications.
- Mission updates.
- Achievement unlocks.
- XP and level updates.
- Circuit reminders.
- Trip updates.
- Group invitations.
- Friend requests.
- Comments and reactions.
- Club and event updates.
- Booking status changes.
- Safety and closure alerts.
- Administrative announcements.

**FR-NOT-001:** Notifications must be generated only for configured events.

**FR-NOT-002:** Users must be able to view their notification history.

**FR-NOT-003:** Users must be able to mark notifications as read.

**FR-NOT-004:** Users must be able to control supported notification preferences.

**FR-NOT-005:** Critical booking and safety information must not be suppressed by ordinary promotional preferences.

**FR-NOT-006:** The system must prevent duplicate notifications for the same event where idempotency applies.

---

# 20. OFFLINE FUNCTIONALITY

## 20.1 Offline content

Supported offline content may include:

- Downloaded destination details.
- Downloaded mission instructions.
- Approved images and media.
- Saved itinerary information.
- Safety instructions.
- Selected map data, where the map provider permits it.

**FR-OFF-001:** Users must be able to access previously downloaded supported content without an internet connection.

**FR-OFF-002:** The application must clearly indicate offline status.

**FR-OFF-003:** Users must be able to identify content that requires an internet connection.

**FR-OFF-004:** Completed offline mission steps must be queued for synchronisation where the mission rules allow offline completion.

**FR-OFF-005:** The system must validate queued submissions on the backend after reconnection.

**FR-OFF-006:** The system must prevent duplicate progress and reward transactions during synchronisation.

**FR-OFF-007:** Conflicting records must follow a defined server-authoritative conflict-resolution policy.

**FR-OFF-008:** Users must be informed if an offline submission cannot be synchronised.

---

# 21. SETTINGS, PRIVACY AND SUPPORT

## 21.1 Settings

Users must be able to manage:

- Language.
- Theme.
- Notification preferences.
- Profile privacy.
- Location permissions.
- Live-location sharing.
- Blocked users.
- Account security.
- Downloaded content.
- Help and support.
- Account deletion.

**FR-SET-001:** Settings changes must be saved to the relevant account or device preferences.

**FR-SET-002:** The application must explain permission requirements before requesting sensitive permissions.

**FR-SET-003:** Users must be able to disable optional location-sharing features.

**FR-SET-004:** Users must be able to view available privacy controls.

## 21.2 Help and support

**FR-SUP-001:** Users must be able to access help information.

**FR-SUP-002:** Users must be able to submit a support request.

**FR-SUP-003:** Support requests must receive a unique reference identifier.

**FR-SUP-004:** Users must be able to view the status of supported requests.

**FR-SUP-005:** Users must be able to report safety issues, incorrect content and inappropriate behaviour.

---

# 22. ADMIN DASHBOARD — SANCHARA OPERATIONS CENTRE

## 22.1 Admin login

**Screen:** Admin Login

**FR-ADM-001:** Administrators must authenticate through a protected admin login.

**FR-ADM-002:** The system must enforce role-based permissions.

**FR-ADM-003:** Administrative sessions must expire according to security policy.

**FR-ADM-004:** Sensitive administrative operations must require appropriate authorisation.

## 22.2 Admin dashboard

Required dashboard information:

- Total registered users.
- Active users.
- Published destinations.
- Destinations awaiting verification.
- Published circuits.
- Published missions.
- Mission completion activity.
- Active trips.
- Booking statistics where integrations exist.
- Pending reports.
- Partner information.
- Regional activity.

**FR-ADM-010:** The dashboard must display data permitted for the administrator's role.

**FR-ADM-011:** Dashboard metrics must use defined calculation rules.

**FR-ADM-012:** The dashboard must identify the reporting period and relevant data freshness.

## 22.3 Region management

**FR-ADM-020:** Administrators must be able to create and manage regions.

**FR-ADM-021:** The geographic hierarchy must support district, taluka, town, village, locality and destination.

**FR-ADM-022:** Geographic records must support stable identifiers.

**FR-ADM-023:** Administrators must be able to update geographic relationships.

**FR-ADM-024:** Geographic boundaries must be sourced from an authoritative dataset.

## 22.4 Destination management

**Screen:** Destination Manager

Actions:

- Create destination.
- Edit destination.
- Add coordinates.
- Add category.
- Upload images.
- Add description.
- Add historical or cultural information.
- Add facilities.
- Add access information.
- Add opening hours.
- Add safety information.
- Add nearby destinations.
- Assign reviewer.
- Submit for approval.
- Publish.
- Unpublish.
- Archive.

**FR-ADM-030:** Administrators must be able to create destination records.

**FR-ADM-031:** Required destination fields must be validated.

**FR-ADM-032:** A destination must not be publicly published before completing the configured review process.

**FR-ADM-033:** Administrators must be able to update destination verification status.

**FR-ADM-034:** The system must maintain destination version history.

**FR-ADM-035:** The system must record who created or modified a destination.

## 22.5 Content verification

**FR-ADM-040:** Each destination and historical mission must support source references.

**FR-ADM-041:** Each record must identify its author and reviewer.

**FR-ADM-042:** Each record must support verification date and review status.

**FR-ADM-043:** The system must support correction history.

**FR-ADM-044:** Expired or outdated information must be flagged for review according to configured rules.

**FR-ADM-045:** Administrators must be able to mark destinations temporarily closed, restricted or awaiting verification.

## 22.6 Discovery Circuit Builder

**FR-ADM-050:** Administrators must be able to create a circuit.

**FR-ADM-051:** Administrators must be able to add and reorder destinations.

**FR-ADM-052:** Administrators must be able to add route and duration information.

**FR-ADM-053:** Administrators must be able to define circuit difficulty and suitability.

**FR-ADM-054:** The system must validate missing or invalid destination references.

**FR-ADM-055:** Circuits must support draft, review, published and archived states.

## 22.7 Mission Studio

**FR-ADM-060:** Mission Designers must be able to create chapters and missions.

**FR-ADM-061:** They must be able to add mission steps and task types.

**FR-ADM-062:** They must be able to configure answers, clues and progressive hints.

**FR-ADM-063:** They must be able to configure Family and Expert modes.

**FR-ADM-064:** They must be able to define completion criteria.

**FR-ADM-065:** They must be able to configure XP, Coins and achievements.

**FR-ADM-066:** They must be able to attach media and approved map locations.

**FR-ADM-067:** They must be able to add safety instructions and accessibility alternatives.

**FR-ADM-068:** They must be able to attach historical and factual sources.

**FR-ADM-069:** They must be able to preview and test a mission before publication.

**FR-ADM-070:** Mission versions must be preserved.

**FR-ADM-071:** Published mission versions must not be silently overwritten.

## 22.8 Partner and business management

**FR-ADM-080:** Administrators must be able to create and manage partner records.

**FR-ADM-081:** Partner records must contain contact and verification information.

**FR-ADM-082:** Administrators must be able to approve or reject partner listings.

**FR-ADM-083:** Administrators must be able to suspend an inactive or non-compliant listing.

**FR-ADM-084:** Partner changes must be recorded.

## 22.9 Transport and accommodation management

**FR-ADM-090:** Transport Managers must be able to maintain approved transport directory records.

**FR-ADM-091:** Accommodation Managers must be able to maintain property listings.

**FR-ADM-092:** Records must identify whether information is manually maintained or supplied through an integration.

**FR-ADM-093:** The system must display data freshness and provider status.

**FR-ADM-094:** Administrators must not be able to falsely mark provider inventory as live-confirmed without an authoritative response.

## 22.10 Community moderation

**FR-ADM-100:** Moderators must be able to view reported posts and accounts.

**FR-ADM-101:** Moderators must be able to review report details.

**FR-ADM-102:** Moderators must be able to dismiss or escalate a report.

**FR-ADM-103:** Authorised moderators must be able to hide content or apply configured account restrictions.

**FR-ADM-104:** Moderation actions must be recorded in an audit log.

## 22.11 Rewards management

**FR-ADM-110:** Administrators must be able to configure XP and Coin values.

**FR-ADM-111:** Administrators must be able to configure badges, seals and challenges.

**FR-ADM-112:** Reward configuration changes must be versioned.

**FR-ADM-113:** Administrators must be able to investigate suspicious reward transactions.

**FR-ADM-114:** Manual reward adjustments must require a reason and an audit record.

## 22.12 Analytics and reporting

**FR-ADM-120:** Administrators must be able to view user activity reports.

**FR-ADM-121:** Administrators must be able to view destination and category engagement.

**FR-ADM-122:** Administrators must be able to view circuit and mission completion rates.

**FR-ADM-123:** Administrators must be able to view transport and accommodation referral statistics where tracking is supported.

**FR-ADM-124:** Administrators must be able to view community reports and moderation trends.

**FR-ADM-125:** Access to personal or sensitive data must be restricted to authorised roles and legitimate purposes.

---

# 23. BACKEND FUNCTIONAL REQUIREMENTS

## 23.1 Identity service

**FR-BE-001:** The backend must create and manage user identities.

**FR-BE-002:** The backend must verify authentication credentials and tokens.

**FR-BE-003:** The backend must enforce account status and access permissions.

**FR-BE-004:** The backend must support secure account recovery.

## 23.2 User profile service

**FR-BE-010:** The backend must store profile information.

**FR-BE-011:** The backend must apply profile visibility rules.

**FR-BE-012:** The backend must maintain user interests and preferences.

## 23.3 Destination and content service

**FR-BE-020:** The backend must retrieve published destinations.

**FR-BE-021:** The backend must support geographic and category-based queries.

**FR-BE-022:** The backend must return destination verification information.

**FR-BE-023:** The backend must support content versioning.

## 23.4 Circuit service

**FR-BE-030:** The backend must retrieve published circuits.

**FR-BE-031:** The backend must calculate or request supported route estimates.

**FR-BE-032:** The backend must maintain user-specific circuit progress.

**FR-BE-033:** The backend must validate circuit completion.

## 23.5 Mission service

**FR-BE-040:** The backend must manage mission definitions and versions.

**FR-BE-041:** The backend must create mission attempts.

**FR-BE-042:** The backend must validate task submissions.

**FR-BE-043:** The backend must track mission progress.

**FR-BE-044:** The backend must determine mission completion.

**FR-BE-045:** The backend must prevent duplicate mission completion and rewards.

## 23.6 Progress and reward service

**FR-BE-050:** The backend must calculate eligible XP and Coin awards.

**FR-BE-051:** The backend must maintain immutable transaction histories.

**FR-BE-052:** The backend must calculate explorer levels.

**FR-BE-053:** The backend must evaluate badge and seal conditions.

**FR-BE-054:** The backend must validate redemption requests.

## 23.7 Trip service

**FR-BE-060:** The backend must create and update trips.

**FR-BE-061:** The backend must manage itinerary stops and trip members.

**FR-BE-062:** The backend must calculate supported trip budgets.

**FR-BE-063:** The backend must record trip expenses and group votes.

## 23.8 Social service

**FR-BE-070:** The backend must manage follows, friendships and blocks.

**FR-BE-071:** The backend must manage posts, comments and reactions.

**FR-BE-072:** The backend must enforce social privacy rules.

**FR-BE-073:** The backend must manage teams, clubs and invitations.

**FR-BE-074:** The backend must process reports and moderation states.

## 23.9 Booking service

**FR-BE-080:** The backend must manage booking requests and provider references.

**FR-BE-081:** The backend must maintain booking status history.

**FR-BE-082:** The backend must distinguish payment status from service booking status.

**FR-BE-083:** The backend must validate payment webhooks.

**FR-BE-084:** The backend must support idempotent booking operations.

**FR-BE-085:** The backend must maintain cancellation, refund and settlement records where applicable.

## 23.10 Notification service

**FR-BE-090:** The backend must generate notifications for configured events.

**FR-BE-091:** The backend must respect user notification preferences where applicable.

**FR-BE-092:** The backend must record delivery status where supported.

## 23.11 Audit service

**FR-BE-100:** The backend must record sensitive administrative actions.

**FR-BE-101:** The backend must record reward adjustments.

**FR-BE-102:** The backend must record relevant content publication and verification changes.

**FR-BE-103:** Audit records must be protected from ordinary user modification.

---

# 24. EXTERNAL INTEGRATION REQUIREMENTS

SANCHARA may integrate with external services for:

- Maps and geocoding.
- Road routing.
- Weather.
- OTP and notifications.
- Transport information.
- Cab services.
- Accommodation providers.
- Payment gateways.
- Analytics.
- Media storage.

**FR-INT-001:** Every integration must use an authorised access method.

**FR-INT-002:** API credentials must be stored securely.

**FR-INT-003:** External data must be mapped to SANCHARA's internal data structure.

**FR-INT-004:** Provider errors must be handled without crashing the application.

**FR-INT-005:** The system must implement suitable timeout and retry rules.

**FR-INT-006:** Repeated requests must not create duplicate transactions.

**FR-INT-007:** External data must display an appropriate freshness status.

**FR-INT-008:** If an integration is unavailable, the application must provide an appropriate fallback such as a verified directory or external booking link.

**FR-INT-009:** The system must not claim real-time availability without a valid provider response.

---

# 25. SYSTEM STATES AND EXPECTED BEHAVIOUR

Every major feature must support appropriate loading, success, empty, error and offline states.

| State | Expected behaviour |
|---|---|
| Loading | Display progress indicator or skeleton |
| Success | Display requested content or confirmation |
| Empty | Explain that no records are available |
| Error | Display meaningful error and recovery action |
| Offline | Display cached content where available |
| Permission denied | Offer an alternative method |
| Unauthorised | Request authentication or access approval |
| Not found | Display a suitable unavailable page |
| Pending review | Explain that verification is incomplete |
| Pending provider confirmation | Do not show booking as confirmed |
| Temporarily unavailable | Display the current availability status |

## 25.1 General system rules

**FR-SYS-001:** The application must not silently discard user-entered data.

**FR-SYS-002:** Important actions must provide visible feedback.

**FR-SYS-003:** Failed operations must not display false success messages.

**FR-SYS-004:** The application must preserve confirmed progress.

**FR-SYS-005:** The system must distinguish estimated, verified, pending and confirmed information.

**FR-SYS-006:** The system must validate important operations on the backend.

**FR-SYS-007:** The system must prevent unauthorised access to protected resources.

**FR-SYS-008:** The system must provide appropriate fallback behaviour when an external service fails.

---

# 26. SECURITY, PRIVACY AND SAFETY REQUIREMENTS

## 26.1 Digital security

**FR-SEC-001:** All network communication must use secure transport.

**FR-SEC-002:** Sensitive credentials and tokens must be protected.

**FR-SEC-003:** The system must validate user input.

**FR-SEC-004:** The backend must enforce authorisation for protected operations.

**FR-SEC-005:** The system must apply suitable rate limits to authentication and abuse-sensitive operations.

**FR-SEC-006:** Payment processing must use a compliant payment provider.

**FR-SEC-007:** Sensitive administrative operations must be auditable.

## 26.2 Location privacy

**FR-SEC-010:** Location access must be requested only when needed.

**FR-SEC-011:** The application must explain why location permission is required.

**FR-SEC-012:** Live-location sharing must be opt-in.

**FR-SEC-013:** Users must be able to stop location sharing.

**FR-SEC-014:** Precise location records must be protected by access controls and retention rules.

## 26.3 Physical safety

**FR-SAFE-001:** Missions must not require access to restricted or unsafe locations.

**FR-SAFE-002:** Safety warnings must be visible before relevant activities begin.

**FR-SAFE-003:** Users must be able to pause or abandon an adventure.

**FR-SAFE-004:** The application must not encourage wildlife disturbance.

**FR-SAFE-005:** The application must not require unsafe night exploration.

**FR-SAFE-006:** Users must be able to access emergency information where configured.

**FR-SAFE-007:** If a destination is reported as unsafe or closed, authorised administrators must be able to suspend affected content.

## 26.4 Compliance

Before public launch, the product must undergo appropriate review for applicable Indian requirements concerning:

- Personal data and privacy.
- Child safety and age-appropriate design.
- Consumer protection.
- Payments and refunds.
- Tourism and guide permissions.
- Transport and accommodation arrangements.
- Advertising and sponsored listings.
- Copyright and media permissions.

---

# 27. CONTENT AND DATA MANAGEMENT

## 27.1 Geographic data hierarchy

The system must support:

District → Taluka → City / Town → Village → Locality → Destination.

**FR-DATA-001:** Every destination must be associated with its geographic hierarchy.

**FR-DATA-002:** Geographic identifiers must remain stable.

**FR-DATA-003:** Destination coordinates must use a consistent geographic reference system.

## 27.2 Content lifecycle

Content states:

1. Draft.
2. Submitted for review.
3. Under review.
4. Approved.
5. Published.
6. Temporarily suspended.
7. Archived.

**FR-DATA-010:** Only authorised users may change content status.

**FR-DATA-011:** Published content must have an identifiable version.

**FR-DATA-012:** Changes to published content must preserve version history.

**FR-DATA-013:** Content must support source references and verification dates.

## 27.3 Media management

**FR-DATA-020:** The system must support destination and mission images.

**FR-DATA-021:** Media records must identify their associated content.

**FR-DATA-022:** The system must support permitted image formats and size limits.

**FR-DATA-023:** Administrators must be able to remove or replace inappropriate or unauthorised media.

**FR-DATA-024:** Copyright and media permissions must be recorded where required.

---

# 28. ANALYTICS AND PRODUCT METRICS

Core product metric: **Meaningful Discovery**.

A meaningful discovery is an experience where a user explores a destination and completes a learning, observation or cultural activity, rather than merely registering a GPS check-in.

Required metrics:

| Area | Metric |
|---|---|
| Discovery | Destinations explored |
| Coverage | Talukas and categories reached |
| Circuits | Circuit starts and completions |
| Planning | Trips created and completed |
| Transport | Searches, referrals and confirmed bookings |
| Accommodation | Views, enquiries and confirmed stays |
| Gameplay | Mission completion and learning outcomes |
| Social | Connections, teams and club participation |
| Business | Partner referrals and completed bookings |
| Trust | Stale listings, booking failures and safety reports |
| Satisfaction | Reviews and user feedback |
| Accessibility | Use of accessible experiences |

**FR-ANA-001:** The system must record defined product events.

**FR-ANA-002:** Analytics must distinguish unique users from total events.

**FR-ANA-003:** Reports must use consistent definitions.

**FR-ANA-004:** Personal data must not be exposed unnecessarily in analytics dashboards.

**FR-ANA-005:** The system must support Complete Journey Rate: the proportion of users progressing from discovery to planning and then completed exploration.

---

# 29. RELEASE PRIORITIES

## 29.1 Phase 1 — MVP: Product foundation

The first functional release must prioritise:

- Registration and login.
- Explorer profiles.
- Language selection.
- District, taluka and village structure.
- Destination discovery.
- Categories and search.
- Destination details.
- Interactive map.
- Initial Discovery Circuits.
- Mission engine.
- Panhala flagship adventure.
- Family and Expert modes.
- Basic XP and achievements.
- Explorer Passport foundation.
- Admin CMS.
- Destination and mission verification.

**MVP milestone:** A user can register, discover destinations, view a circuit, start a mission, complete an adventure and see the resulting progress in their Passport.

## 29.2 Phase 2 — Travel planning

- Trip creation.
- Itinerary builder.
- Route estimates.
- Budget calculator.
- ST route directory.
- Cab directory and enquiries.
- Accommodation directory.
- Saved trips.
- Offline destination and mission content.

**Milestone:** A user can organise and plan a practical journey.

## 29.3 Phase 3 — Social and progression

- Explorer profiles.
- Find friends.
- Activity feed.
- Teams.
- Clubs.
- Group adventures.
- Challenges.
- Leaderboards.
- Full XP and Coin economy.
- Badges and destination seals.
- Chronicle.

**Milestone:** Users can build a social exploration community.

## 29.4 Phase 4 — Live booking ecosystem

- Authorised transport integrations.
- Cab booking.
- Accommodation availability.
- Payment gateway.
- Booking management.
- Cancellation and refunds.
- Partner dashboard.
- Reconciliation and settlement.

**Milestone:** Users can book supported services through verified partners.

## 29.5 Phase 5 — Expansion

- Guide marketplace.
- Local experience marketplace.
- Advanced circuit optimisation.
- Seasonal experiences.
- Additional districts.
- Advanced personalisation.
- Tourism analytics.

**Milestone:** SANCHARA operates as an expandable multi-region tourism platform.

---

# 30. ACCEPTANCE CRITERIA

The product must not be considered functionally ready merely because screens have been designed or buttons are visible.

Each feature must pass its applicable acceptance tests.

## 30.1 Account acceptance

- A new user can register.
- Verification works.
- Duplicate accounts are handled.
- Login and logout work.
- Profile information can be updated.
- Access restrictions are enforced.

## 30.2 Discovery acceptance

- Published destinations load.
- Search returns relevant records.
- Category filters work.
- Destination details open.
- Save and unsave actions work.
- Unverified information is clearly identified.

## 30.3 Map and circuit acceptance

- Destination markers appear correctly.
- Marker selection opens the correct destination.
- Circuit stops appear in the correct order.
- Route information is labelled according to its data source.
- Circuit progress is saved.

## 30.4 Mission acceptance

- A mission can be started.
- Tasks load correctly.
- Valid answers are accepted.
- Invalid answers are handled.
- Hints work according to configuration.
- Progress persists after app closure.
- Completion is validated by the backend.
- Rewards are awarded only once.
- Unsafe or unavailable locations are handled appropriately.

## 30.5 Trip acceptance

- Users can create and edit trips.
- Stops can be added, removed and reordered.
- Budget calculations update correctly.
- Group invitations work.
- Confirmed bookings are not silently modified.

## 30.6 Social acceptance

- Profiles respect privacy settings.
- Follow and block operations work.
- Posts and comments can be moderated.
- Group membership permissions are enforced.
- Live location is not exposed without consent.

## 30.7 Admin acceptance

- Admin authentication works.
- Role permissions are enforced.
- Destination records can be created and reviewed.
- Mission versions are preserved.
- Content publication is controlled.
- Moderation actions are recorded.
- Reward adjustments are auditable.

## 30.8 Integration acceptance

- External service failures are handled.
- Provider responses are validated.
- Duplicate requests do not create duplicate transactions.
- Payment success is distinguished from booking confirmation.
- Live-data status is displayed correctly.

---

# 31. FINAL FUNCTIONAL DEFINITION

SANCHARA must operate as one connected system.

A typical user journey must work as follows:

1. A user registers and creates an Explorer profile.
2. The user opens Discover and selects a destination.
3. The user views destination details and its map location.
4. The user explores nearby destinations or selects a Discovery Circuit.
5. The user creates a trip and organises the itinerary.
6. The user checks available transport and accommodation information.
7. The user starts an available mission.
8. The user explores the real destination and completes configured tasks.
9. The backend validates completion and awards eligible XP and rewards.
10. The user views the achievement in the Explorer Passport.
11. The user may share the discovery with friends or a team.
12. The user's completed experience remains available in their travel history.

**The central functional objective is to connect destination discovery, practical journey planning, real-world exploration, meaningful gameplay and personal travel memories in one coherent application.**

---

# 32. DOCUMENT CONTROL AND OPEN DECISIONS

The following items require confirmation during detailed product and technical design:

| Item | Current status |
|---|---|
| Product name and positioning | Defined |
| Initial launch geography | Kolhapur district |
| Primary mobile navigation | Defined |
| Core tourism categories | Defined |
| Mission structure | Defined |
| Mission completion engine | Requirements defined; detailed rules configurable |
| XP and level model | Initial proposed values |
| Coin and redemption model | Initial proposed values |
| Map provider | To be selected after regional testing |
| Routing provider | To be selected |
| Authentication provider | To be selected |
| Payment gateway | To be selected |
| Transport API access | Dependent on provider authorisation |
| Accommodation API access | Dependent on provider authorisation |
| Cloud infrastructure | To be selected |
| Detailed API request/response schemas | To be specified |
| Detailed database schema | To be finalised |
| Legal and compliance review | Required before launch |
| Accessibility testing | Required |
| Field testing | Required |

**Document status:** Functional requirements baseline for SANCHARA design and development.

**Important:** A requirement marked as defined describes intended system behaviour. It does not mean the feature has been coded, integrated, tested or deployed.
