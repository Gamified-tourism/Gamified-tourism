# SANCHARA
# TECHNICAL_ARCHITECTURE.md

**Product:** SANCHARA – Gamified Tourism Platform  
**Product Category:** Location-Based Gamified Tourism  
**Initial Launch Region:** Kolhapur District, Maharashtra, India  
**Target Platforms:** Android, iOS and Web  
**Architecture Style:** Modular Monolith with API-First Design  
**Primary Database:** PostgreSQL with PostGIS  
**Backend Architecture:** REST API  
**Frontend Architecture:** Cross-Platform Mobile Application and Web Application  
**Document Type:** Technical Architecture and Developer Specification  
**Status:** Proposed Architecture for MVP Development

---

# 1. DOCUMENT PURPOSE

This document defines the technical architecture required to develop SANCHARA.

It describes:

- Overall system architecture
- Frontend and backend technologies
- Application modules
- Database architecture
- API architecture
- Authentication and authorisation
- Location-based services
- GPS check-in verification
- Game engine and progression
- Tourism content management
- Time Traveller content system
- Trip and route management
- Tourism partner integrations
- Admin dashboard
- Security and privacy
- Cloud infrastructure
- Testing and deployment
- Scalability and future development

This document serves as a technical reference for:

- Software architects
- Frontend developers
- Backend developers
- Mobile developers
- Database developers
- Game developers
- DevOps engineers
- UI/UX designers
- Quality assurance teams
- Technical mentors and incubators

The implementation must remain consistent with:

1. SANCHARA_GAME_DESIGN_DOCUMENT.md
2. UX_ARCHITECTURE.md
3. TECHNICAL_ARCHITECTURE.md

---

# 2. PRODUCT TECHNICAL VISION

## 2.1 Technical Objective

Develop a cross-platform tourism application that combines geographical exploration, tourism information, interactive gameplay, historical storytelling and digital achievements.

The system must support real-world destination exploration while maintaining reliable user accounts, mission verification, progression and content management.

## 2.2 Core Technical Requirements

The system must:

1. Support Android and iOS applications.
2. Provide a responsive web experience.
3. Display tourism destinations using geographical coordinates.
4. Support location-based discovery and check-ins.
5. Manage missions and challenges.
6. Track XP, levels and achievements.
7. Maintain a digital Adventure Passport.
8. Store and display historical content.
9. Support trip planning and destination collections.
10. Provide administrative content management.
11. Support tourism-business listings.
12. Support Marathi, English and Hindi.
13. Allow expansion to multiple cities and districts.
14. Maintain security, reliability and user privacy.

## 2.3 Architecture Principles

### A. Modular Architecture

The platform should be divided into independent functional modules with clearly defined responsibilities.

### B. API-First Development

Mobile and web applications should communicate with the backend through documented APIs.

### C. Single Source of Truth

User progress, rewards, mission status and verified destination data must be managed by the backend.

### D. Scalable Content Management

Tourism information should be manageable without requiring application updates.

### E. Location-Aware Design

Geographical functionality must be designed around GPS accuracy, permission limitations, network availability and safety.

### F. Security by Design

Authentication, authorisation, validation and data protection must be incorporated from the beginning.

### G. Cost-Controlled MVP

The initial architecture should avoid unnecessary microservices, expensive infrastructure and complex integrations.

---

# 3. PROPOSED TECHNOLOGY STACK

The following is the recommended technology stack for SANCHARA.

These are architectural recommendations, not existing implementation commitments. Final selection should consider developer availability, budget, technical expertise and incubator support.

## 3.1 Technology Overview

| Layer | Recommended Technology | Purpose |
|---|---|---|
| Mobile Frontend | Flutter | Android and iOS |
| Web Frontend | Next.js with React | Web application |
| Backend | NestJS with TypeScript | Business logic and APIs |
| Database | PostgreSQL | Structured application data |
| Geospatial Database | PostGIS | Geographic queries and spatial data |
| Cache | Redis | Caching and temporary data |
| File Storage | S3-compatible object storage | Images, audio and media |
| Authentication | Backend-managed authentication | User accounts and sessions |
| Maps | Google Maps Platform or Mapbox | Map display and routing |
| Notifications | Firebase Cloud Messaging | Push notifications |
| Admin Panel | Next.js | Administrative operations |
| API Documentation | OpenAPI / Swagger | API specifications |
| Version Control | GitHub | Source code management |
| Deployment | Docker | Consistent application environments |
| Monitoring | Sentry and infrastructure monitoring | Error and performance tracking |
| Analytics | Privacy-conscious product analytics | User behaviour measurement |

## 3.2 Why Flutter?

Flutter is recommended because:

- A shared codebase can support Android and iOS.
- It provides flexible UI development.
- It supports location services through platform integrations.
- It supports map SDK integrations.
- It allows consistent interface development.
- It can reduce duplicated mobile development effort.

Native integrations may still be required for background location, camera, notifications and other platform-specific features.

## 3.3 Why Next.js?

Next.js is recommended for:

- Tourism discovery website.
- Destination information pages.
- Administrative dashboard.
- Tourism partner dashboard.
- Responsive web interfaces.
- Search-engine-friendly public destination pages.

## 3.4 Why NestJS?

NestJS provides:

- Modular backend organisation.
- TypeScript support.
- Structured APIs.
- Dependency injection.
- Authentication integrations.
- Validation and error handling.
- Testing support.
- Clear separation of business logic.

## 3.5 Why PostgreSQL and PostGIS?

SANCHARA depends on geographical information.

PostgreSQL provides relational data management, while PostGIS enables spatial operations such as:

- Nearby destination searches.
- Distance calculations.
- Geographic filtering.
- Point-in-radius queries.
- Destination clustering support.
- Spatial relationships.

---

# 4. HIGH-LEVEL SYSTEM ARCHITECTURE

## 4.1 Architecture Overview

```text
                  SANCHARA USERS
                         |
          +--------------+--------------+
          |                             |
     MOBILE APP                     WEB APP
      Flutter                       Next.js
          |                             |
          +--------------+--------------+
                         |
                      HTTPS
                         |
                  API GATEWAY /
                 BACKEND ENTRY
                         |
                  NESTJS BACKEND
                         |
        +----------------+----------------+
        |                |                |
    USER MODULE      TOURISM MODULE    GAME MODULE
        |                |                |
   Authentication    Destinations      Missions
   User Profiles     Categories        Challenges
   Preferences       Circuits          XP and Levels
        |                |                |
        +----------------+----------------+
                         |
                ADDITIONAL MODULES
                         |
      +------------------+-------------------+
      |                  |                   |
  MAP SERVICES       TRIP SERVICES       PASSPORT
      |                  |                   |
  PostGIS             Itineraries        Achievements
  GPS Validation      Routes             Badges
  Geofencing          Saved Trips        Progress
      |
      +--------------------------------------+
                         |
                   DATA LAYER
                         |
      +------------------+------------------+
      |                  |                  |
  PostgreSQL          Redis           Object Storage
  + PostGIS           Cache           Images / Audio
      |
      +--------------------------------------+
                         |
                 EXTERNAL SERVICES
                         |
      +------------------+------------------+
      |                  |                  |
  Maps Provider     Notifications       Analytics
      |
  Booking / Payment Integrations
  (Future Phase)
                         |
                 ADMIN DASHBOARD
                     Next.js
                         |
                  ADMIN APIs
                         |
              Content and Operations
```

## 4.2 Architecture Style

SANCHARA should initially use a **Modular Monolith**.

A modular monolith is a single deployable backend application divided into logically separated modules.

Benefits:

- Lower initial infrastructure costs.
- Easier development and deployment.
- Simpler debugging.
- Centralised data consistency.
- Easier MVP implementation.
- Future separation into services when justified.

Microservices are not recommended for the first release because they introduce additional deployment, networking, monitoring and data-consistency complexity.

---

# 5. SYSTEM MODULE ARCHITECTURE

## 5.1 Core Modules

The backend should contain the following modules.

| Module | Responsibilities |
|---|---|
| Authentication | Registration, login and sessions |
| User Management | Profiles and preferences |
| Tourism Management | Destinations and categories |
| Content Management | Tourism information and media |
| Geospatial Services | Coordinates and nearby searches |
| Map Services | Map data and route integration |
| Trip Management | Trips and itineraries |
| Mission Engine | Mission definitions and execution |
| Verification Engine | Mission completion validation |
| Game Engine | XP, levels and progression |
| Achievement Engine | Badges and awards |
| Adventure Passport | User exploration records |
| Time Traveller | Historical stories and timelines |
| Partner Management | Tourism-business listings |
| Offer Management | Approved offers and promotions |
| Notification Engine | Push and in-app notifications |
| Social Module | User contributions and sharing |
| Moderation | Reports and content review |
| Analytics | Product and business metrics |
| Admin Management | Operational permissions |

Each module must own its business rules and expose defined interfaces to other modules.

---

# 6. FRONTEND ARCHITECTURE

## 6.1 Mobile Application

Technology: Flutter

The mobile application is the primary interface for real-world tourism exploration.

### Mobile Modules

```text
MOBILE APPLICATION
│
├── Core
│   ├── App Configuration
│   ├── Navigation
│   ├── Theme
│   ├── Localization
│   └── Error Handling
│
├── Authentication
│   ├── Login
│   ├── Registration
│   └── Guest Access
│
├── Discover
│   ├── Home
│   ├── Search
│   ├── Categories
│   └── Destinations
│
├── Map
│   ├── Map Display
│   ├── Destination Markers
│   ├── Nearby Places
│   └── Location Services
│
├── Trips
│   ├── Create Trip
│   ├── Itinerary
│   └── Saved Trips
│
├── Play
│   ├── Missions
│   ├── Quizzes
│   ├── Challenges
│   └── Time Traveller
│
├── Passport
│   ├── XP
│   ├── Levels
│   ├── Badges
│   └── Visited Places
│
├── Social
│   ├── Feed
│   ├── Sharing
│   └── Contributions
│
└── Profile
    ├── Account
    ├── Settings
    └── Privacy
```

## 6.2 Frontend State Management

Recommended: Riverpod or another established Flutter state-management solution.

Requirements:

- Centralised application state.
- Authentication state management.
- Loading and error states.
- API response handling.
- Local caching.
- Mission progress state.
- Language preference state.
- Map and location state.

State management must not allow the frontend to independently award XP or declare a mission verified.

## 6.3 Web Application

Technology: Next.js and React.

The web application should contain:

1. Public tourism discovery pages.
2. Destination information pages.
3. Trip-planning interface where supported.
4. User account interface.
5. Admin operations dashboard.
6. Tourism partner dashboard.

The web interface must use the same backend business rules and permission model as the mobile application.

---

# 7. BACKEND ARCHITECTURE

## 7.1 Backend Responsibilities

The backend is responsible for:

- Authentication and authorisation.
- User account management.
- Tourism content retrieval.
- Destination management.
- Geographical queries.
- Trip management.
- Mission assignment.
- Mission verification.
- XP calculation.
- Level progression.
- Badge awards.
- Passport updates.
- Notifications.
- Partner management.
- Content moderation.
- Analytics data collection.

## 7.2 Backend Module Structure

```text
backend/
│
├── src/
│   │
│   ├── main.ts
│   ├── app.module.ts
│   │
│   ├── common/
│   │   ├── guards/
│   │   ├── decorators/
│   │   ├── filters/
│   │   ├── interceptors/
│   │   ├── validators/
│   │   └── utilities/
│   │
│   ├── config/
│   │
│   ├── auth/
│   ├── users/
│   ├── tourism/
│   ├── destinations/
│   ├── categories/
│   ├── content/
│   ├── geography/
│   ├── maps/
│   ├── trips/
│   ├── circuits/
│   ├── missions/
│   ├── verification/
│   ├── game-engine/
│   ├── achievements/
│   ├── passport/
│   ├── time-traveller/
│   ├── partners/
│   ├── offers/
│   ├── notifications/
│   ├── social/
│   ├── moderation/
│   ├── analytics/
│   └── admin/
│
├── database/
│   ├── migrations/
│   ├── seeds/
│   └── schema/
│
├── tests/
│
├── Dockerfile
├── package.json
└── README.md
```

## 7.3 API Design

Use REST APIs with JSON responses.

Base URL example:

```text
https://api.sanchara.in/api/v1
```

API requirements:

- Consistent endpoint naming.
- Versioning.
- Request validation.
- Authentication.
- Permission checks.
- Pagination.
- Standard error responses.
- Rate limiting.
- API documentation.

The API must not expose database credentials, internal infrastructure information or private user data.

---

# 8. DATABASE ARCHITECTURE

## 8.1 Database Design Principles

Use PostgreSQL as the primary relational database and PostGIS for spatial data.

Database design must provide:

- Unique identifiers.
- Referential integrity.
- Appropriate indexes.
- Data validation.
- Audit information.
- Created and updated timestamps.
- Soft deletion where appropriate.
- Controlled data retention.

## 8.2 Core Database Entities

### A. User Management

| Table | Purpose |
|---|---|
| users | Main user accounts |
| user_profiles | User profile details |
| user_preferences | Language and application preferences |
| user_sessions | Session management |
| user_roles | Role assignments |
| roles | Available permission roles |
| permissions | Permission definitions |

### B. Tourism Management

| Table | Purpose |
|---|---|
| regions | Cities, districts and regions |
| destinations | Tourism destinations |
| destination_categories | Tourism categories |
| destination_media | Destination images and media |
| destination_translations | Multilingual content |
| destination_sources | References and verification records |
| destination_facilities | Facilities and visitor information |
| circuits | Discovery Circuits |
| circuit_destinations | Destinations in each circuit |

### C. Trip Management

| Table | Purpose |
|---|---|
| trips | User-created trips |
| trip_destinations | Destinations associated with trips |
| trip_notes | User notes |
| trip_preferences | Travel preferences |

### D. Game Management

| Table | Purpose |
|---|---|
| missions | Mission definitions |
| mission_requirements | Completion conditions |
| mission_translations | Localised mission content |
| mission_submissions | User submissions |
| mission_verifications | Verification results |
| user_missions | User mission progress |
| xp_transactions | XP history |
| levels | Level definitions |
| badges | Badge definitions |
| user_badges | Earned badges |
| achievements | Achievement definitions |
| user_achievements | Earned achievements |

### E. Adventure Passport

| Table | Purpose |
|---|---|
| passport_records | User exploration records |
| visited_destinations | Verified destination visits |
| passport_events | Passport activity history |

### F. Time Traveller

| Table | Purpose |
|---|---|
| historical_stories | Historical story records |
| historical_periods | Historical periods |
| historical_timeline_events | Timeline information |
| historical_media | Historical media |
| historical_sources | Historical references |
| story_translations | Localised story content |

### G. Business and Partner Management

| Table | Purpose |
|---|---|
| partners | Tourism partners |
| partner_users | Partner account associations |
| partner_listings | Business listings |
| partner_offers | Offers and promotions |
| partner_submissions | Pending partner changes |

### H. System Management

| Table | Purpose |
|---|---|
| notifications | In-app notifications |
| notification_preferences | Notification settings |
| user_reports | User-generated reports |
| moderation_actions | Moderation records |
| audit_logs | Administrative audit trail |
| analytics_events | Product event records |

## 8.3 Important Database Relationships

```text
USERS
  |
  +---- USER_PROFILES
  |
  +---- USER_PREFERENCES
  |
  +---- TRIPS
  |        |
  |        +---- TRIP_DESTINATIONS
  |                    |
  |                    +---- DESTINATIONS
  |
  +---- USER_MISSIONS
  |        |
  |        +---- MISSIONS
  |        |
  |        +---- MISSION_SUBMISSIONS
  |        |
  |        +---- XP_TRANSACTIONS
  |
  +---- USER_BADGES
  |
  +---- PASSPORT_RECORDS
  |
  +---- VISITED_DESTINATIONS

REGIONS
  |
  +---- DESTINATIONS
           |
           +---- DESTINATION_CATEGORIES
           |
           +---- DESTINATION_MEDIA
           |
           +---- DESTINATION_SOURCES
           |
           +---- MISSIONS
           |
           +---- HISTORICAL_STORIES

CIRCUITS
  |
  +---- CIRCUIT_DESTINATIONS
             |
             +---- DESTINATIONS

PARTNERS
  |
  +---- PARTNER_LISTINGS
  |
  +---- PARTNER_OFFERS
```

## 8.4 Geospatial Data Model

Destination coordinates must be stored using PostGIS geography or geometry types, with a clearly defined spatial reference system.

Recommended fields:

| Field | Type | Purpose |
|---|---|---|
| id | UUID | Destination ID |
| name | VARCHAR | Destination name |
| region_id | UUID | Region reference |
| category_id | UUID | Category reference |
| location | GEOGRAPHY(Point, 4326) | Geographic coordinates |
| address | TEXT | Address |
| geofence_radius_m | INTEGER | Configured verification radius |
| status | ENUM | Publication status |
| created_at | TIMESTAMP | Record creation |
| updated_at | TIMESTAMP | Last update |

Geofence radius is a configurable operational value, not a universal guarantee of GPS accuracy.

---

# 9. AUTHENTICATION AND AUTHORISATION

## 9.1 Authentication Requirements

Users must be able to:

- Register.
- Sign in.
- Sign out.
- Recover accounts.
- Manage account preferences.
- Continue as a guest where permitted.

Recommended authentication options:

- Email and password.
- Mobile OTP.
- Supported social sign-in providers.

The initial MVP should select only the authentication methods that can be implemented and secured properly.

## 9.2 Authentication Flow

```text
User Opens Application
        |
        v
Check Authentication
        |
   +----+----+
   |         |
Logged In  Not Logged In
   |         |
   v         v
Main App   Login / Guest
             |
             v
       Authentication
             |
             v
       Issue Session
             |
             v
          Main App
```

## 9.3 Security Requirements

- Secure password hashing.
- Short-lived access tokens.
- Refresh-token rotation where applicable.
- Secure token storage.
- Session revocation.
- Authentication rate limiting.
- OTP expiration.
- Login attempt controls.

Never store plain-text passwords or expose authentication secrets in the mobile application.

## 9.4 Role-Based Access Control

Recommended roles:

- Guest
- User
- Premium User
- Tourism Partner
- Content Contributor
- Content Reviewer
- Administrator
- Super Administrator

Each role must have explicitly defined permissions.

A user must not be able to access admin or partner operations merely by modifying frontend requests.

---

# 10. LOCATION AND GEOSPATIAL ARCHITECTURE

## 10.1 Objective

Location services are a fundamental part of SANCHARA.

They enable destination discovery, nearby-place searches, route information and eligible location-based missions.

## 10.2 Location Data Flow

```text
Mobile Application
       |
       v
Request Location Permission
       |
       v
Obtain Device Coordinates
       |
       v
Validate Location Availability
       |
       v
Send Required Coordinates to Backend
       |
       v
Geospatial Query
       |
       v
PostGIS Database
       |
       v
Nearby Destination Results
       |
       v
Display on Map
```

## 10.3 Nearby Destination Search

Input:

- Latitude
- Longitude
- Search radius
- Category filter
- Pagination parameters

Backend processing:

1. Validate coordinate ranges.
2. Apply the requested radius.
3. Execute spatial query.
4. Apply destination publication rules.
5. Return matching destinations.
6. Calculate or return distance information.

Example endpoint:

```http
GET /api/v1/destinations/nearby?lat=16.70&lng=74.24&radius=5000
```

The example coordinates are illustrative, not a guaranteed current user location.

## 10.4 Geospatial Query Example

```sql
SELECT
    id,
    name,
    ST_Distance(
        location,
        ST_SetSRID(
            ST_MakePoint(:longitude, :latitude),
            4326
        )::geography
    ) AS distance_meters
FROM destinations
WHERE status = 'published'
AND ST_DWithin(
    location,
    ST_SetSRID(
        ST_MakePoint(:longitude, :latitude),
        4326
    )::geography,
    :radius_meters
)
ORDER BY distance_meters ASC;
```

The production implementation must use parameterised queries and appropriate spatial indexes.

## 10.5 GPS Check-in Verification

GPS check-in is used to determine whether a user appears to be within an eligible destination's configured geofence.

### Check-in Workflow

```text
User Opens Mission
        |
        v
Mission Requirements Loaded
        |
        v
User Requests Check-in
        |
        v
Mobile Obtains Location
        |
        v
Submit Coordinates and Accuracy
        |
        v
Backend Validates Request
        |
        v
Calculate Distance to Destination
        |
        v
Check Geofence Conditions
        |
        v
Apply Verification Rules
        |
   +----+----+
   |         |
Eligible   Not Eligible
   |         |
   v         v
Pending /   Retry / Explain
Verified    Failure
   |
   v
Award Eligible Progress
```

### Verification Inputs

- Destination coordinates.
- User latitude and longitude.
- Reported horizontal accuracy.
- Recorded timestamp.
- Mission requirements.
- Destination geofence configuration.
- Available anti-fraud signals.

### Verification Rules

A check-in may be accepted when:

- The destination is published and active.
- The mission is available.
- The reported location meets configured accuracy requirements.
- The measured distance satisfies the configured geofence.
- The request satisfies time and duplicate-submission rules.
- Any additional mission-specific verification is successful.

### Important Limitations

GPS coordinates supplied by a mobile device are not cryptographic proof of physical presence.

Users may manipulate device locations or submit inaccurate coordinates.

Therefore:

- Do not trust frontend coordinates alone.
- Apply server-side validation.
- Detect suspicious repeated patterns.
- Use platform integrity signals where appropriate.
- Use additional evidence for high-value rewards.
- Require manual review where risk is high.

Do not use GPS check-ins as proof that a user entered a dangerous or restricted location.

## 10.6 Background Location

Background tracking is not required for the first MVP.

The application should prefer foreground location access when users actively use nearby discovery or check-in features.

Background location should only be introduced if a clearly justified feature requires it and the necessary platform permissions and privacy requirements are satisfied.

---

# 11. MAP AND ROUTING INTEGRATION

## 11.1 Map Provider

Potential providers:

- Google Maps Platform
- Mapbox
- OpenStreetMap-based services

The final provider must be selected after reviewing:

- India coverage.
- Map quality.
- Routing availability.
- API pricing.
- Usage limits.
- Licensing.
- Attribution requirements.
- SDK support.
- Data privacy.

OpenStreetMap data is not equivalent to a free unlimited hosted map service. A suitable tile or routing provider must still be selected.

## 11.2 Map Functions

- Display destinations.
- Display user location.
- Show destination markers.
- Search nearby destinations.
- Filter categories.
- Display circuits.
- Open destination previews.
- Provide supported navigation handoff.

## 11.3 Routing

Routing may use a selected external provider.

SANCHARA should not independently invent route distances or travel times.

Where routing services are unavailable, show destination locations without fabricated route estimates.

## 11.4 Provider Abstraction

The map implementation should use a provider interface so the system can replace or supplement its map provider without redesigning the entire application.

---

# 12. GAME ENGINE ARCHITECTURE

## 12.1 Objective

The Game Engine manages mission progression, XP, levels, achievements and rewards.

The backend must remain authoritative for all progression and reward calculations.

## 12.2 Game Engine Components

1. Mission Manager
2. Mission Verification
3. Progression Manager
4. XP Calculator
5. Level Manager
6. Achievement Manager
7. Badge Manager
8. Reward Manager
9. Leaderboard Service, if implemented

## 12.3 Mission Lifecycle

```text
MISSION CREATED
      |
      v
MISSION REVIEWED
      |
      v
MISSION PUBLISHED
      |
      v
MISSION AVAILABLE
      |
      v
USER STARTS MISSION
      |
      v
MISSION IN PROGRESS
      |
      v
USER SUBMITS COMPLETION
      |
      v
VERIFICATION
      |
      v
MISSION COMPLETED
      |
      v
XP / BADGE ELIGIBILITY
      |
      v
PASSPORT UPDATED
```

## 12.4 Mission Data

Each mission must contain:

- Mission ID.
- Mission title.
- Mission description.
- Mission category.
- Mission type.
- Associated destination.
- Difficulty.
- Requirements.
- Verification method.
- Reward configuration.
- Availability period.
- Safety instructions.
- Source references.
- Publication status.

## 12.5 XP Management

XP must be awarded through a controlled transaction system.

Example:

```text
Mission Verified
       |
       v
Check Duplicate Reward
       |
       v
Calculate XP
       |
       v
Create XP Transaction
       |
       v
Update User XP Balance
       |
       v
Check Level Threshold
       |
       v
Update Level if Eligible
       |
       v
Evaluate Achievements
```

### XP Transaction Fields

| Field | Purpose |
|---|---|
| id | Unique transaction ID |
| user_id | User reference |
| mission_id | Associated mission |
| amount | XP awarded or adjusted |
| transaction_type | Award, adjustment or reversal |
| idempotency_key | Prevent duplicate processing |
| created_at | Transaction timestamp |

XP history should be append-only for normal operations. Corrections should be recorded as compensating transactions rather than silently overwriting previous records.

## 12.6 Idempotency

Mission completion must be processed idempotently.

If a user submits the same completed mission multiple times due to network retry, the backend must not award duplicate XP.

Use a unique idempotency key or equivalent database constraint.

## 12.7 Level Progression

Level thresholds should be configurable.

Example:

| Level | Example XP Threshold |
|---|---:|
| Level 1 | 0 |
| Level 2 | 100 |
| Level 3 | 300 |
| Level 4 | 600 |
| Level 5 | 1,000 |

These are illustrative values only. Final thresholds must be established during game balancing.

## 12.8 Achievement Engine

The system should support:

- Destination achievements.
- Mission achievements.
- Category achievements.
- Circuit achievements.
- Exploration milestones.
- Special event achievements.

Achievement conditions must be configurable and evaluated by trusted backend logic.

---

# 13. ADVENTURE PASSPORT ARCHITECTURE

## 13.1 Purpose

The Adventure Passport stores the user's verified exploration history and achievements.

## 13.2 Data Sources

The Passport obtains data from:

- Verified destination visits.
- Completed missions.
- XP transactions.
- Level progression.
- Earned badges.
- Eligible achievements.

## 13.3 Passport Update Workflow

```text
Mission Verified
      |
      v
Game Engine
      |
      +---- XP Transaction
      |
      +---- Badge Evaluation
      |
      +---- Achievement Evaluation
      |
      +---- Destination Visit Record
      |
      v
Passport Records Updated
      |
      v
Mobile Application Refresh
```

## 13.4 Important Rule

A destination should not automatically be marked as a verified visit merely because a user opened its information page or viewed it on a map.

The system must distinguish:

- Viewed destination.
- Saved destination.
- Planned destination.
- Location-verified visit.
- Mission-verified visit.

---

# 14. TIME TRAVELLER TECHNICAL ARCHITECTURE

## 14.1 Objective

Time Traveller provides destination-specific historical information through structured, multilingual content.

## 14.2 Content Model

Each historical story may contain:

- Story ID.
- Destination ID.
- Story title.
- Historical period.
- Introduction.
- Story sections.
- Timeline events.
- Images.
- Audio.
- Source references.
- Content classification.
- Translation status.
- Reviewer information.
- Publication status.

## 14.3 Historical Content Classification

Each information item must be classified as one of:

1. Documented History
2. Archaeological or Architectural Evidence
3. Religious Narrative
4. Folklore
5. Oral History
6. Scholarly Interpretation

The interface must communicate these classifications accurately.

## 14.4 Historical Content Workflow

```text
Content Created
      |
      v
Source References Added
      |
      v
Historical Review
      |
      v
Translation Review
      |
      v
Media and Copyright Review
      |
      v
Approval
      |
      v
Publication
```

## 14.5 Media Management

Store historical images and audio in object storage.

The database should store:
- File identifier.
- Storage location.
- Media type.
- Copyright or usage status.
- Attribution.
- Related story.
- Publication status.

Large media files should not be stored directly in PostgreSQL.

---

# 15. TRIP AND ITINERARY ARCHITECTURE

## 15.1 Trip Management

The trip module allows users to create and manage journeys.

Functions:

- Create trip.
- Add destinations.
- Remove destinations.
- Arrange destination order.
- Save itinerary.
- Edit trip details.
- View route information.

## 15.2 Trip Data Structure

A trip contains:

- Trip ID.
- User ID.
- Trip name.
- Region.
- Start date, if provided.
- End date, if provided.
- Travel mode.
- Trip status.
- Created timestamp.

Trip destinations contain:

- Trip ID.
- Destination ID.
- Sequence number.
- Optional planned date.
- Optional notes.

## 15.3 Route Processing

The frontend sends selected destinations and travel mode to the backend.

The backend requests route information from the configured routing provider, where necessary.

The application then displays the returned route information.

Route optimisation should be an optional future enhancement, not a mandatory MVP feature.

---

# 16. TOURISM CONTENT MANAGEMENT SYSTEM

## 16.1 Objective

Provide an administrative content system for managing destinations, categories, stories, images and tourism information.

## 16.2 Destination Management

Administrators must be able to:

- Create destinations.
- Edit destinations.
- Assign categories.
- Add coordinates.
- Add descriptions.
- Upload images.
- Add visitor information.
- Add source references.
- Translate content.
- Submit for approval.
- Publish or unpublish.

## 16.3 Content Status

Recommended statuses:

- Draft
- Submitted
- Under Review
- Revision Required
- Approved
- Published
- Suspended
- Archived

## 16.4 Content Versioning

Important destination and historical records should retain version information.

The system should record:
- Previous version.
- Updated version.
- Editor.
- Reviewer.
- Update timestamp.
- Reason for changes.

## 16.5 Content Quality Control

Every published destination should have:

- Verified name.
- Category.
- Location.
- Description.
- Source references.
- Image usage information.
- Publication approval.
- Last verification date.

Opening hours, entry charges and availability should only be displayed when supported by sufficiently current information.

---

# 17. MULTILINGUAL ARCHITECTURE

## 17.1 Supported Languages

- Marathi
- English
- Hindi

## 17.2 Technical Requirements

The application should support localisation independently of business logic.

Store translations using a structured content model.

Recommended translation fields:

- Entity ID.
- Language code.
- Translated title.
- Translated description.
- Translated instructions.
- Translation status.
- Reviewer.
- Updated timestamp.

## 17.3 Language Fallback

If a translation is unavailable:

1. Use the approved default language.
2. Clearly indicate the available language.
3. Do not silently display incorrect or machine-generated translations as verified content.

## 17.4 Font and Text Rendering

Use fonts that correctly support Devanagari and Latin scripts.

Layouts must support variable text lengths and multilingual input.

---

# 18. TOURISM PARTNER AND BUSINESS ARCHITECTURE

## 18.1 Partner Types

- Hotels
- Resorts
- Homestays
- Restaurants
- Adventure operators
- Local experience providers
- Tourism guides
- Approved local businesses

## 18.2 Partner Onboarding

```text
Partner Registration
       |
       v
Business Information
       |
       v
Verification Documents
       |
       v
Admin Review
       |
       v
Approval / Rejection
       |
       v
Partner Dashboard Access
       |
       v
Manage Approved Listing
```

## 18.3 Partner Features

- Manage business profile.
- Submit listing changes.
- Add approved images.
- Submit promotional offers.
- Manage booking links.
- View listing engagement.

## 18.4 Revenue Integration

Future revenue mechanisms may include:

- Sponsored destination placement.
- Sponsored missions.
- Partner promotions.
- Affiliate referrals.
- Booking commissions.
- Premium tourism experiences.

The initial MVP should not require a complex payment system unless a validated business requirement justifies it.

## 18.5 Affiliate Tracking

Where affiliate referrals are implemented, record:

- Referral ID.
- Partner ID.
- User or session reference, where permitted.
- Referral timestamp.
- Destination or offer.
- Click identifier.
- Conversion status, where supplied by the partner.
- Commission information, where available.

Affiliate attribution must follow partner terms and privacy requirements.

Sponsored content and affiliate relationships must be disclosed clearly.

---

# 19. ADMIN DASHBOARD ARCHITECTURE

## 19.1 Technology

Next.js and React.

## 19.2 Admin Modules

1. Operations Dashboard
2. User Management
3. Destination Management
4. Category Management
5. Circuit Builder
6. Mission Studio
7. Time Traveller Content
8. Content Verification
9. Tourism Partner Management
10. Offer Management
11. Moderation
12. Analytics
13. Roles and Permissions
14. Audit Logs

## 19.3 Administrative Security

- Role-based permissions.
- Secure authentication.
- Administrative session controls.
- Audit logs.
- Restricted access to personal data.
- Approval workflows.
- Sensitive-operation confirmation.

## 19.4 Audit Log Requirements

Record:

- Administrator ID.
- Action performed.
- Affected record.
- Timestamp.
- Previous and updated values where appropriate.
- Relevant reason.
- Request or correlation identifier.

Sensitive information must not be unnecessarily copied into logs.

---

# 20. API ARCHITECTURE

## 20.1 API Standards

- REST architecture.
- JSON request and response format.
- HTTPS.
- Versioned endpoints.
- Standard error structures.
- Input validation.
- Pagination.
- Authentication and authorisation.
- Rate limiting.

Base URL:

```text
/api/v1
```

## 20.2 Authentication APIs

```http
POST /auth/register
POST /auth/login
POST /auth/logout
POST /auth/refresh
POST /auth/forgot-password
GET  /auth/me
```

## 20.3 User APIs

```http
GET    /users/me
PATCH  /users/me
GET    /users/me/preferences
PATCH  /users/me/preferences
DELETE /users/me
```

## 20.4 Tourism APIs

```http
GET /regions
GET /regions/:regionId
GET /categories
GET /destinations
GET /destinations/:destinationId
GET /destinations/nearby
GET /destinations/:destinationId/media
GET /destinations/:destinationId/stories
```

## 20.5 Map APIs

```http
GET /map/destinations
GET /map/nearby
GET /map/circuits
GET /map/destinations/:destinationId
```

## 20.6 Trip APIs

```http
POST   /trips
GET    /trips
GET    /trips/:tripId
PATCH  /trips/:tripId
DELETE /trips/:tripId

POST   /trips/:tripId/destinations
DELETE /trips/:tripId/destinations/:destinationId
PATCH  /trips/:tripId/destinations/reorder
```

## 20.7 Mission APIs

```http
GET  /missions
GET  /missions/:missionId
POST /missions/:missionId/start
POST /missions/:missionId/submit
GET  /users/me/missions
GET  /users/me/missions/:missionId
```

## 20.8 Verification APIs

```http
POST /verification/location-checkin
GET  /verification/submissions/:submissionId
POST /verification/submissions/:submissionId/retry
```

Retry must only be available when allowed by mission rules.

## 20.9 Game APIs

```http
GET /game/progression
GET /game/xp-history
GET /game/levels
GET /game/achievements
GET /game/badges
```

## 20.10 Passport APIs

```http
GET /passport
GET /passport/destinations
GET /passport/missions
GET /passport/badges
GET /passport/history
```

## 20.11 Time Traveller APIs

```http
GET /stories
GET /stories/:storyId
GET /destinations/:destinationId/timeline
GET /stories/:storyId/media
```

## 20.12 Partner APIs

```http
POST /partners/register
GET  /partners/me
PATCH /partners/me
GET  /partners/me/listings
POST /partners/me/offers
GET  /partners/me/analytics
```

Partner routes require the appropriate partner role.

## 20.13 Admin APIs

```http
GET   /admin/dashboard
GET   /admin/users
GET   /admin/destinations
POST  /admin/destinations
PATCH /admin/destinations/:id

GET   /admin/missions
POST  /admin/missions
PATCH /admin/missions/:id

GET   /admin/content/review
POST  /admin/content/:id/approve
POST  /admin/content/:id/reject

GET   /admin/partners
GET   /admin/reports
GET   /admin/audit-logs
```

All admin APIs must enforce permissions server-side.

## 20.14 Standard API Response

Example success response:

```json
{
  "success": true,
  "data": {
    "id": "destination-uuid",
    "name": "Example Destination"
  },
  "meta": {
    "requestId": "request-identifier"
  }
}
```

Example error response:

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The submitted information is invalid."
  },
  "meta": {
    "requestId": "request-identifier"
  }
}
```

The actual implementation must use a consistent response contract and avoid exposing sensitive internal error details.

---

# 21. NOTIFICATION ARCHITECTURE

## 21.1 Notification Types

- Mission updates.
- Mission completion.
- Achievement unlocked.
- Trip reminders.
- Approved partner offers.
- Important destination updates.
- Account and security notifications.

## 21.2 Notification Flow

```text
Backend Event
      |
      v
Notification Engine
      |
      v
Check User Preferences
      |
      v
Prepare Notification
      |
      v
Push Notification Provider
      |
      v
Mobile Application
```

Users must be able to manage non-essential notification preferences.

Push notifications must not expose sensitive personal information.

---

# 22. FILE AND MEDIA STORAGE

## 22.1 Storage Architecture

Use object storage for:

- Destination photographs.
- Historical images.
- Audio stories.
- Video content.
- User profile images.
- Approved user contributions.
- Administrative documents where required.

## 22.2 File Upload Requirements

- Validate file type.
- Validate file size.
- Generate unique file identifiers.
- Scan uploaded files where supported.
- Restrict access to private files.
- Use signed URLs where appropriate.
- Store media metadata in the database.
- Maintain copyright and attribution information.

## 22.3 Image Optimisation

Use:
- Responsive image sizes.
- Compressed formats.
- Thumbnail generation.
- Lazy loading.
- Caching.
- CDN delivery where justified.

---

# 23. SECURITY AND PRIVACY ARCHITECTURE

## 23.1 Application Security

Implement:

- HTTPS for all application communication.
- Secure authentication.
- Server-side authorisation.
- Input validation.
- SQL injection protection.
- Rate limiting.
- Secure session management.
- File-upload restrictions.
- Dependency vulnerability checks.
- Audit logging.
- Backup and recovery.

## 23.2 Data Protection

The application must collect only the information required for its functions.

Personal data may include:

- Name.
- Email or mobile number.
- Account preferences.
- User-generated content.
- Location data where permission is granted.
- Mission and exploration history.

The platform must establish clear purposes, retention periods, access controls and deletion processes for personal data.

## 23.3 Location Privacy

- Explain why location access is needed.
- Request permissions contextually.
- Avoid unnecessary background tracking.
- Do not publicly display a user's precise location history by default.
- Restrict access to location records.
- Apply appropriate retention rules.
- Allow users to manage applicable privacy settings.

## 23.4 India Data Protection

The platform must be designed to comply with applicable Indian data-protection requirements, including the Digital Personal Data Protection Act, 2023 and rules and notifications in force at the time of launch.

Legal review is required before commercial launch.

Where children may use the platform, implement age-appropriate safeguards and comply with applicable requirements for children's personal data.

## 23.5 Security Testing

Before launch:
- Authentication testing.
- API authorisation testing.
- Database access testing.
- File-upload testing.
- Location manipulation testing.
- Rate-limit testing.
- Vulnerability assessment.
- Backup restoration testing.

---

# 24. PERFORMANCE AND SCALABILITY

## 24.1 Performance Goals

The following are proposed engineering targets, not measured performance claims.

| Area | Initial Target |
|---|---|
| Standard API response | p95 under 500 ms, excluding external-provider latency |
| Main screen loading | Optimise for under 3 seconds on typical supported devices and networks |
| Map display | Load progressively |
| Image loading | Use thumbnails and caching |
| Mission submission | Return a clear result or pending state |
| Database queries | Indexed and monitored |
| Error monitoring | Capture production application errors |

## 24.2 Scalability Strategy

### Phase 1: Kolhapur Pilot

- One modular backend.
- PostgreSQL and PostGIS.
- Basic Redis caching where necessary.
- Object storage.
- Limited integrations.
- Managed hosting.

### Phase 2: Maharashtra Expansion

- Database query optimisation.
- Improved caching.
- CDN for media.
- Background job processing.
- Better analytics.
- Increased server capacity.

### Phase 3: Multi-State Expansion

- Horizontal application scaling.
- Read replicas where justified.
- More robust job processing.
- Regional content management.
- Advanced monitoring.
- Service separation where justified by scale.

Microservices should only be introduced when measurable scaling or team-ownership requirements justify them.

---

# 25. OFFLINE AND NETWORK FAILURE HANDLING

## 25.1 Offline Requirements

The application should support limited offline behaviour.

Potential offline features:

- Previously loaded destination details.
- Cached images.
- Saved trip information.
- Downloaded historical content where licensed and supported.

## 25.2 Online-Only Operations

The following operations require server validation:

- Account authentication.
- Mission verification.
- XP award.
- Badge award.
- Reward redemption.
- Partner transactions.
- Content publication.

## 25.3 Synchronisation

When connectivity returns:

1. Identify pending actions.
2. Validate action ownership.
3. Check expiration and mission rules.
4. Submit requests safely.
5. Prevent duplicate submissions.
6. Update local state from the server response.

The frontend must not display an unverified mission as completed simply because a user tapped a completion button while offline.

---

# 26. ANALYTICS AND MONITORING

## 26.1 Product Analytics Events

Recommended events:

- app_opened
- onboarding_completed
- registration_completed
- destination_viewed
- destination_saved
- map_opened
- nearby_search_completed
- trip_created
- mission_viewed
- mission_started
- mission_submitted
- mission_verified
- xp_awarded
- badge_unlocked
- story_viewed
- partner_offer_viewed
- referral_clicked

## 26.2 Business Metrics

- Daily active users.
- Monthly active users.
- Registration conversion.
- Destination engagement.
- Mission completion rate.
- Repeat visits.
- Trip creation.
- Partner engagement.
- Referral clicks.
- Booking conversions where partner data is available.

## 26.3 Monitoring

Monitor:

- API availability.
- Backend errors.
- Database performance.
- External API failures.
- Authentication failures.
- Mission verification errors.
- Notification failures.
- Storage usage.

Analytics and monitoring systems must avoid collecting unnecessary personal data.

---

# 27. DEVELOPMENT ENVIRONMENTS

The project should use three separate environments.

## 27.1 Development

Purpose:
- Active coding.
- Feature development.
- Local testing.
- Mock data.

## 27.2 Staging

Purpose:
- Integration testing.
- User acceptance testing.
- Test accounts.
- Production-like configuration.
- Pilot demonstrations.

## 27.3 Production

Purpose:
- Live user access.
- Real tourism data.
- Approved partner content.
- Production analytics.
- Backups and monitoring.

Development and staging credentials must never be reused in production.

---

# 28. CI/CD AND DEPLOYMENT

## 28.1 Source Code Management

Use GitHub repositories with protected branches and controlled pull requests.

Recommended branches:

- main
- develop
- feature/*
- fix/*
- release/*

## 28.2 CI Pipeline

```text
Developer Commit
      |
      v
Code Review
      |
      v
Automated Checks
      |
      v
Unit Tests
      |
      v
Build Validation
      |
      v
Security / Dependency Checks
      |
      v
Staging Deployment
      |
      v
Integration and Acceptance Testing
      |
      v
Production Approval
      |
      v
Production Deployment
```

## 28.3 Deployment Requirements

- Environment-specific configuration.
- Secure secret management.
- Database migrations.
- Rollback plan.
- Health checks.
- Error monitoring.
- Backup verification.

Mobile application releases must also follow Google Play and Apple App Store requirements.

---

# 29. TESTING STRATEGY

## 29.1 Unit Testing

Test individual functions and business rules.

Examples:
- XP calculation.
- Level thresholds.
- Mission eligibility.
- Badge conditions.
- Input validation.

## 29.2 Integration Testing

Test interactions between:

- Backend and database.
- Backend and map provider.
- Mission engine and verification engine.
- Game engine and Passport.
- Notification engine and provider.

## 29.3 API Testing

Test:
- Valid requests.
- Invalid requests.
- Unauthorised requests.
- Duplicate submissions.
- Rate limits.
- Pagination.
- Error responses.

## 29.4 Mobile Testing

Test:
- Android and iOS layouts.
- GPS permission states.
- Weak network.
- Offline behaviour.
- Location accuracy.
- Camera permissions, where used.
- App lifecycle.
- Notifications.

## 29.5 Field Testing

Conduct real-world tests at selected Kolhapur destinations.

Verify:
- Destination coordinates.
- Geofence suitability.
- GPS accuracy.
- Map marker placement.
- Mission instructions.
- Accessibility.
- Safety information.
- Network coverage.

## 29.6 User Acceptance Testing

Test with actual tourists and target users.

Measure:
- Ease of onboarding.
- Destination discovery.
- Mission understanding.
- Trip planning.
- Mission completion.
- Perceived usefulness.
- App stability.

---

# 30. MVP DEVELOPMENT ROADMAP

## Phase 1 – Technical Foundation

Deliverables:

- Repository setup.
- Development environment.
- Backend foundation.
- Database configuration.
- Authentication.
- API documentation.
- Basic mobile application.
- Basic admin application.

## Phase 2 – Tourism Foundation

Deliverables:

- Region management.
- Destination management.
- Category management.
- Search.
- Destination detail APIs.
- Map integration.
- Nearby destination queries.
- Content verification.

## Phase 3 – Game Foundation

Deliverables:

- Mission management.
- Mission listing.
- Mission submission.
- Location check-in.
- Verification rules.
- XP transactions.
- Level progression.
- Badge management.
- Adventure Passport.

## Phase 4 – Trip and Storytelling

Deliverables:

- Trip creation.
- Itinerary management.
- Discovery Circuits.
- Time Traveller content.
- Historical timeline.
- Multilingual content support.

## Phase 5 – Partner and Operations

Deliverables:

- Tourism partner onboarding.
- Partner listings.
- Admin dashboard.
- Content moderation.
- Basic analytics.
- Notifications.

## Phase 6 – Testing and Pilot Launch

Deliverables:

- Security testing.
- Field GPS testing.
- User acceptance testing.
- Performance testing.
- Production deployment.
- Kolhapur pilot launch.

---

# 31. MVP FEATURE PRIORITY

| Feature | Priority | Release |
|---|---|---|
| Registration and login | Essential | MVP |
| Guest exploration | Essential | MVP |
| Destination discovery | Essential | MVP |
| Search and categories | Essential | MVP |
| Interactive map | Essential | MVP |
| Destination information | Essential | MVP |
| Nearby destinations | Essential | MVP |
| Location check-in | Essential | MVP |
| Missions and quizzes | Essential | MVP |
| XP and progression | Essential | MVP |
| Adventure Passport | Essential | MVP |
| Basic admin dashboard | Essential | MVP |
| Basic trip planning | High | MVP / next iteration |
| Time Traveller | High | Phase 2 |
| Discovery Circuits | High | Phase 2 |
| Partner dashboard | Medium | Phase 2 |
| Accommodation booking integration | Medium | Phase 3 |
| Social community | Medium | Phase 3 |
| Group challenges | Medium | Phase 3 |
| AR/VR | Future | Later |
| AI recommendations | Future | Later |
| Advanced leaderboards | Future | Later |
| Advanced payment integration | Future | Later |

The development team must confirm the final MVP scope against available budget, development capacity and pilot requirements.

---

# 32. ESTIMATED DEVELOPMENT TEAM

A practical initial team could include:

| Role | Responsibility |
|---|---|
| Founder / Product Owner | Vision, requirements and business decisions |
| UI/UX Designer | Wireframes, UI and interaction design |
| Flutter Developer | Android and iOS application |
| Backend Developer | APIs, database and business logic |
| Web Developer | Public website and admin dashboard |
| QA Tester | Functional and integration testing |
| Tourism Content Researcher | Destination information and verification |
| GIS / Mapping Specialist | Spatial data and map validation |

Some roles can be combined during the MVP stage.

The founder may manage product requirements, destination research, UX direction and tourism-content coordination, while technical development is handled by qualified developers.

---

# 33. INITIAL INFRASTRUCTURE COST CONTROL

The initial infrastructure should be small and managed.

Recommended approach:

- Use a managed PostgreSQL database with PostGIS support.
- Use managed object storage.
- Start with one backend deployment.
- Use free development tiers where appropriate.
- Avoid unnecessary microservices.
- Cache frequently accessed public tourism information.
- Monitor map API usage.
- Optimise media before uploading.
- Set usage alerts and spending limits.
- Use a staging environment with controlled resources.

Actual costs depend on hosting provider, storage, map usage, notifications, traffic and development choices.

Third-party map APIs, SMS OTP and some cloud services may incur charges even during development.

Do not assume that a free-tier service will remain free after the pilot grows.

---

# 34. TECHNICAL RISKS AND MITIGATION

| Risk | Impact | Mitigation |
|---|---|---|
| GPS inaccuracies | Incorrect check-ins | Accuracy thresholds and server validation |
| Location spoofing | Reward abuse | Fraud signals and additional verification |
| Poor network | Failed user actions | Caching and controlled retry |
| Incorrect tourism data | Loss of trust | Source verification and review |
| Incorrect historical information | Reputational risk | Historical content classification and review |
| High map API usage | Increased costs | Usage monitoring and caching |
| Duplicate mission rewards | Game economy abuse | Idempotent transactions |
| Unauthorised access | Data exposure | RBAC and security testing |
| Slow application | Poor retention | Performance monitoring |
| Content inconsistency | Poor user experience | Centralised CMS |
| Vendor dependency | Migration difficulty | Provider abstraction |
| Scope expansion | Delayed launch | Strict MVP prioritisation |

---

# 35. TECHNICAL ACCEPTANCE CRITERIA

The initial system is ready for pilot testing when:

1. Users can register and authenticate securely.
2. Users can explore destinations without requiring unnecessary permissions.
3. Destination information is retrieved from the backend.
4. Map markers correspond to stored geographical coordinates.
5. Nearby destination queries return valid results.
6. Users can view and start eligible missions.
7. Mission submissions are validated on the server.
8. Duplicate submissions do not generate duplicate rewards.
9. XP transactions are recorded reliably.
10. Level progression is calculated consistently.
11. Earned badges appear in the Passport.
12. Verified destination visits are recorded correctly.
13. Administrators can manage and publish approved content.
14. Historical content displays source and classification information.
15. Role-based permissions are enforced.
16. Error and offline states are handled.
17. The application works on supported Android and iOS devices.
18. Data backups and restoration procedures are tested.
19. Security and privacy checks are completed.
20. The Kolhapur pilot has passed real-world field testing.

---

# 36. FINAL TECHNICAL ARCHITECTURE SUMMARY

SANCHARA will initially use a modular, API-first architecture.

**Mobile Application:** Flutter

**Web Application:** Next.js and React

**Backend:** NestJS and TypeScript

**Database:** PostgreSQL with PostGIS

**Cache:** Redis where required

**Media Storage:** S3-compatible object storage

**Maps:** Configurable mapping and routing provider

**Notifications:** Firebase Cloud Messaging

**Administration:** Next.js dashboard

**Deployment:** Docker-based environments with managed infrastructure

The platform is organised into core modules:

- Authentication
- User Management
- Tourism Management
- Geospatial Services
- Map Services
- Trip Management
- Mission Engine
- Verification Engine
- Game Engine
- Achievement Engine
- Adventure Passport
- Time Traveller
- Partner Management
- Notifications
- Moderation
- Analytics
- Administration

The first development release will focus on the essential tourism discovery and gameplay experience for Kolhapur District.

The system will be designed to support additional destinations, regions, tourism partners and users without requiring a complete architectural redesign.

**END OF TECHNICAL_ARCHITECTURE.md**
