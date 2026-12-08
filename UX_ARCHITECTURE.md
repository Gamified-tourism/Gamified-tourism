# SANCHARA
# UX_ARCHITECTURE.md

**Product:** SANCHARA – Gamified Tourism Platform  
**Initial Launch:** Kolhapur District, Maharashtra, India  
**Product Category:** Location-Based Gamified Tourism  
**Core Experience:** Heritage Meets Modern Gaming  
**Signature Feature:** Time Traveller  
**Adventure System:** Adventure & Treasure Hunt  
**Collection System:** Adventure Passport  
**Supported Languages:** Marathi, English and Hindi  
**Target Platforms:** Android, iOS and Web  
**Document Type:** User Experience Architecture  
**Status:** Product Design Specification  

---

# 1. DOCUMENT PURPOSE

This document defines the complete User Experience (UX) Architecture of SANCHARA.

It establishes how users discover destinations, plan journeys, explore real-world locations, participate in missions, experience historical storytelling, collect achievements and interact with tourism-related services.

It also defines the information architecture, navigation structure, user journeys, screen hierarchy, interaction behaviour, interface states and administrative workflows required for product design and software development.

This document serves as a reference for:

- UI/UX designers
- Product designers
- Frontend developers
- Backend developers
- Game developers
- Tourism-content teams
- Product managers
- Quality assurance teams

The UX architecture must remain consistent with the SANCHARA Game Design Document and Technical Architecture.

# 2. PRODUCT EXPERIENCE VISION

## 2.1 Vision

SANCHARA transforms conventional tourism into an interactive, location-based exploration experience.

Instead of simply visiting destinations, users discover places, complete factual missions, explore historical information, participate in activities and build a digital record of their journeys.

The platform combines:

- Tourism discovery
- Interactive geographical exploration
- Location-based gameplay
- Historical storytelling
- Adventure challenges
- Educational experiences
- Digital achievements
- Local tourism engagement

## 2.2 Core Experience Philosophy

**Heritage Meets Modern Gaming**

The application should combine the authenticity of real destinations with the engagement of modern game interfaces.

The experience must feel like a tourism platform enhanced by gaming, rather than a conventional game containing tourism information.

## 2.3 UX Principles

1. Tourism First: Real destinations and useful travel information remain central.
2. Gameplay Integration: Missions and achievements encourage exploration.
3. Authenticity: All tourism and historical information must be sourced and verified.
4. Simplicity: Navigation and essential actions must be easy to understand.
5. Accessibility: Information and interactions must be usable by diverse audiences.
6. Safety: Users must never be encouraged to enter restricted or dangerous locations.
7. Scalability: The experience must support additional destinations and cities.
8. Transparency: Rewards, conditions, costs and limitations must be clearly communicated.

# 3. TARGET USERS

## 3.1 Primary User Groups

### A. Individual Explorers

People exploring destinations independently.

Needs:
- Discover nearby destinations.
- Understand local attractions.
- Find routes and travel information.
- Complete individual missions.
- Collect achievements.

### B. Families

Families travelling together.

Needs:
- Family-friendly destinations.
- Suitable activities.
- Clear accessibility and safety information.
- Educational experiences.
- Group-friendly journeys.

### C. Friends and Groups

Groups interested in interactive tourism.

Needs:
- Shared exploration.
- Group challenges.
- Adventure activities.
- Mission participation.
- Achievement sharing.

### D. History and Heritage Enthusiasts

Users interested in historical and cultural destinations.

Needs:
- Verified historical information.
- Architectural and cultural interpretation.
- Historical timelines.
- Heritage routes.
- Detailed destination information.

### E. Adventure Seekers

Users interested in outdoor and adventure experiences.

Needs:
- Adventure destinations.
- Verified activity information.
- Difficulty levels.
- Safety information.
- Operator and availability details.

### F. Guided Tour Participants

Users exploring destinations through organised tours.

Needs:
- Guided itineraries.
- Tour information.
- Destination explanations.
- Group journey coordination.

## 3.2 User Roles

| Role | Main Responsibilities |
|---|---|
| Guest User | Explore publicly available tourism information |
| Registered User | Access profile, missions, progress and passport |
| Premium User | Access eligible paid features and experiences |
| Group Participant | Participate in supported group experiences |
| Tourism Partner | Manage approved business listings and offers |
| Content Contributor | Submit destination or tourism information for review |
| Content Reviewer | Verify submitted information |
| Administrator | Manage platform operations |
| Super Administrator | Manage system-wide settings and permissions |

Role permissions must be controlled by the backend.

# 4. INFORMATION ARCHITECTURE

## 4.1 Primary Product Modules

SANCHARA is organised around the following experience modules:

1. Discover
2. Move
3. Stay
4. Trips
5. Play
6. Connect
7. Adventure Passport
8. Trust & Safety

### Discover

Purpose: Help users find destinations and tourism experiences.

Includes:
- Destination discovery
- Search
- Categories
- Nearby places
- Recommended destinations
- Discovery Circuits
- Destination information
- Tourism stories

### Move

Purpose: Help users understand geographical relationships and travel between destinations.

Includes:
- Interactive map
- User location
- Destination markers
- Navigation handoff
- Route information
- Nearby attractions
- Circuit mapping

### Stay

Purpose: Provide accommodation and visitor-service discovery.

Includes:
- Hotels
- Resorts
- Homestays
- Other approved accommodation listings
- Facilities
- Contact information
- Partner offers
- Booking or external booking links where supported

### Trips

Purpose: Help users organise and manage tourism journeys.

Includes:
- Create a trip
- Select destinations
- Choose a travel mode
- Build an itinerary
- View journey details
- Saved trips
- Completed trips

### Play

Purpose: Provide the gamified exploration experience.

Includes:
- Missions
- Challenges
- Quizzes
- Adventure activities
- Location check-ins
- Time Traveller
- XP
- Badges
- Rewards

### Connect

Purpose: Support tourism-related social interaction.

Includes:
- Share achievements
- Share trips
- Explore community content
- Group exploration where enabled
- User-generated contributions subject to moderation

### Adventure Passport

Purpose: Maintain a digital record of exploration and achievements.

Includes:
- Visited destinations
- Completed missions
- Collected badges
- Earned achievements
- Discovery progress
- Journey history

### Trust & Safety

Purpose: Maintain reliable and safe tourism experiences.

Includes:
- Safety guidelines
- Restricted-location notices
- Reporting
- Content verification
- Privacy controls
- Permissions management
- Emergency information where verified

# 5. GLOBAL NAVIGATION ARCHITECTURE

## 5.1 Primary Navigation

The mobile application uses five primary navigation destinations.

| Tab | Purpose | Main Content |
|---|---|---|
| Discover | Find tourism experiences | Home, search, categories, destinations |
| Map | Explore geographically | Map, nearby places, routes |
| Trips | Organise journeys | Itineraries, saved trips, completed trips |
| Social | Connect and share | Community, shared achievements, groups |
| Passport | Track progress | XP, badges, missions, destination collection |

The primary navigation should remain consistent throughout the authenticated application.

## 5.2 Navigation Hierarchy

```text
SANCHARA
│
├── Splash Screen
│
├── Onboarding
│   ├── Introduction
│   ├── Language Selection
│   ├── Permission Explanation
│   └── Account Access
│
├── Main Application
│   │
│   ├── DISCOVER
│   │   ├── Home
│   │   ├── Search
│   │   ├── Categories
│   │   ├── Nearby
│   │   ├── Discovery Circuits
│   │   ├── Destination Details
│   │   └── Tourism Stories
│   │
│   ├── MAP
│   │   ├── Interactive Map
│   │   ├── Destination Markers
│   │   ├── Nearby Attractions
│   │   ├── Circuit Routes
│   │   └── Route Information
│   │
│   ├── TRIPS
│   │   ├── My Trips
│   │   ├── Create Trip
│   │   ├── Select Destinations
│   │   ├── Itinerary
│   │   └── Trip Details
│   │
│   ├── SOCIAL
│   │   ├── Community Feed
│   │   ├── Shared Achievements
│   │   ├── User Contributions
│   │   └── Group Exploration
│   │
│   └── PASSPORT
│       ├── Overview
│       ├── XP and Level
│       ├── Badges
│       ├── Visited Places
│       ├── Completed Missions
│       └── Journey History
│
└── ACCOUNT AND SETTINGS
    ├── User Profile
    ├── Edit Profile
    ├── Language
    ├── Notifications
    ├── Privacy
    ├── Permissions
    ├── Help and Support
    └── Logout
```

## 5.3 Navigation Behaviour

- The five primary tabs must remain accessible from the main application.
- Selecting a destination must open its detail page.
- Users should be able to return to their previous screen without losing progress.
- Search should be accessible from Discover.
- Destination-related map actions should open the relevant map view.
- Mission completion should update the user's progress and Passport.
- Account settings should remain accessible independently of the primary navigation.

# 6. USER ONBOARDING ARCHITECTURE

## 6.1 Onboarding Objective

Introduce SANCHARA, explain its purpose and help users access the tourism experience with minimal friction.

## 6.2 Onboarding Flow

```text
App Launch
    ↓
Splash Screen
    ↓
Introduction Screens
    ↓
Select Language
    ↓
Choose Region / Destination
    ↓
Explain Location Permissions
    ↓
Optional Notification Permission
    ↓
Continue as Guest / Sign In / Register
    ↓
Discover Home
```

## 6.3 Screen Specifications

### Screen 1: Splash Screen

Elements:
- SANCHARA logo
- Brand identity
- Loading indicator

Behaviour:
- Load essential application configuration.
- Check authentication state.
- Check application version.
- Redirect to onboarding or main application.

### Screen 2: Introduction

Explain the main product benefits:

- Discover destinations.
- Explore through interactive missions.
- Experience historical stories.
- Collect achievements.

The introduction should be short and skippable where appropriate.

### Screen 3: Language Selection

Supported:
- English
- मराठी
- हिन्दी

Requirements:
- Display language names clearly.
- Allow users to change language later.
- Store the selected language in the user profile or local preferences.

### Screen 4: Region Selection

Initial region:
- Kolhapur District

Future expansion:
- Other districts and cities.

Users must be able to change their selected region when additional destinations become available.

### Screen 5: Location Permission

Explain why location access is useful:

- Nearby destination discovery.
- Location-based missions.
- Check-in verification.
- Navigation assistance.

Location access must be requested in context, with a clear explanation.

Users must still be able to explore available content without granting location permission.

### Screen 6: Account Access

Options:
- Continue as Guest
- Sign In
- Create Account

Guest users may explore public tourism information. Account creation is required for features that need persistent identity and synchronised progress.

# 7. DISCOVER MODULE UX

## 7.1 Discover Home

The Discover Home is the primary landing screen after onboarding.

### Main Screen Structure

1. Header
2. Location or selected region
3. Search bar
4. Featured destination
5. Explore by category
6. Nearby destinations
7. Discovery Circuits
8. Recommended experiences
9. Popular missions
10. Tourism stories

### Header

Elements:
- SANCHARA logo
- Current region
- Notification icon
- User profile icon

### Search Bar

Users can search for:
- Destination names
- Forts
- Temples
- Lakes
- Museums
- Heritage sites
- Nature destinations
- Adventure activities
- Accommodation
- Tourism services

Search results must be categorised and relevant.

### Explore by Category

The content system supports twelve tourism categories:

1. Heritage and Historical Places
2. Religious and Spiritual Places
3. Architecture and Museums
4. Nature and Wildlife
5. Lakes and Water Destinations
6. Adventure and Outdoor Activities
7. Cultural Experiences
8. Food and Local Experiences
9. Markets and Shopping
10. Rural and Community Tourism
11. Accommodation and Stay
12. Events and Festivals

Category names and final taxonomy should be centrally configurable by administrators.

## 7.2 Destination Cards

Each destination card may display:

- Destination image
- Destination name
- Category
- Location
- Short description
- Distance, when location data is available
- Relevant experience tags
- Mission availability, if applicable

Cards must not display unverified ratings, opening hours, ticket prices or availability.

## 7.3 Destination Detail Screen

The destination detail screen is the central information page for each tourism location.

### Information Structure

**A. Destination Overview**
- Name
- Cover image
- Category
- Location
- Introduction

**B. About the Destination**
- Historical background
- Cultural significance
- Architectural information
- Natural significance
- Relevant factual details

**C. Visitor Information**
- Address
- Verified visiting hours, if available
- Entry information, if available
- Accessibility information, if available
- Visitor guidelines

**D. Location**
- Map
- Coordinates
- Nearby destinations
- Verified routes

**E. Experience**
- Available missions
- Related quizzes
- Adventure experiences
- Time Traveller content

**F. Planning**
- Add to Trip
- Save Destination
- View on Map
- Share Destination

**G. Sources**
- Information references
- Image credits
- Last verification date

The destination detail screen must clearly distinguish verified facts from folklore, religious narratives and oral histories.

# 8. MAP MODULE UX

## 8.1 Objective

Provide a geographical interface for discovering and understanding tourism destinations across Kolhapur District.

## 8.2 Main Map Screen

Elements:
- Interactive map
- Current-location indicator
- Search
- Category filters
- Destination markers
- Nearby destinations
- Circuit overlays where available
- Map/list view toggle

## 8.3 Destination Markers

Markers should be visually differentiated by destination category.

Examples:
- Heritage
- Religious
- Nature
- Adventure
- Museum
- Water destination

Selecting a marker opens a destination preview card.

Preview card elements:
- Image
- Name
- Category
- Short description
- View Details
- Directions

## 8.4 Map Interactions

- Zoom in and out.
- Pan across the map.
- Select destination markers.
- Filter destinations.
- View destination information.
- Open supported external navigation.
- View available Discovery Circuits.

## 8.5 Location-Based Interaction

Location access supports nearby discovery and eligible missions.

The application must:
- Explain location requirements.
- Request only necessary permissions.
- Handle location denial.
- Handle GPS inaccuracies.
- Handle weak connectivity.
- Avoid awarding check-ins solely from an unverified user claim.

Location verification must use backend-defined rules and appropriate anti-fraud measures.

## 8.6 Safety Requirements

- Never route users through restricted areas.
- Do not encourage entry into unsafe structures.
- Do not use GPS check-ins as proof that a dangerous location has been accessed safely.
- Display verified safety restrictions.
- Avoid claiming that a route is open unless current availability is confirmed.

# 9. TRIPS MODULE UX

## 9.1 Objective

Allow users to organise destinations into a structured travel itinerary.

## 9.2 My Trips Screen

Sections:
- Upcoming Trips
- Draft Trips
- Completed Trips
- Saved Circuits

## 9.3 Create Trip Flow

```text
Open Trips
    ↓
Create New Trip
    ↓
Select Region
    ↓
Select Destinations
    ↓
Choose Travel Dates (Optional)
    ↓
Select Travel Mode
    ↓
Arrange Destinations
    ↓
Review Itinerary
    ↓
Save Trip
```

## 9.4 Trip Details Screen

Elements:
- Trip name
- Selected destinations
- Destination sequence
- Map overview
- Travel mode
- Estimated travel information, where supported
- Notes
- Saved status

## 9.5 Itinerary Rules

- Users must be able to add and remove destinations.
- Destination order should be editable.
- Travel estimates must come from a reliable routing provider.
- Unavailable or unverified routes must be identified.
- Opening hours and event schedules must not be invented.
- Users must be able to save an itinerary without starting navigation.

# 10. PLAY MODULE UX

## 10.1 Objective

The Play experience turns real-world destination exploration into structured interactive gameplay.

The experience must be based on verified places, factual content and safe activities.

## 10.2 Game Modes

SANCHARA supports the following exploration modes:

### A. Solo Exploration

Individual users complete eligible missions and collect achievements.

### B. Family Exploration

Family-friendly experiences and missions designed for shared participation.

### C. Friends and Group Exploration

Group-based participation where supported by the product.

### D. Expert Exploration

Deeper destination information, heritage interpretation and more challenging factual activities.

### E. Guided Exploration

Experiences associated with organised tours or approved guides.

Mode availability depends on destination content and the implemented MVP scope.

## 10.3 Play Home

Elements:
- Current level
- XP progress
- Active missions
- Nearby missions
- Available challenges
- Time Traveller
- Adventure Passport progress
- Earned badges

## 10.4 Mission Architecture

Every mission must contain:

| Field | Description |
|---|---|
| Mission ID | Unique identifier |
| Mission Name | Display title |
| Mission Type | Check-in, quiz, exploration or other approved type |
| Destination | Associated location |
| Description | Mission objective |
| Instructions | Completion steps |
| Requirements | Conditions for completion |
| Verification Method | How completion is validated |
| Reward | Approved XP or badge |
| Difficulty | Assigned difficulty |
| Safety Notes | Relevant visitor restrictions |
| Source References | Supporting factual content |
| Availability | Active, inactive or scheduled |

## 10.5 Mission Types

### 1. Location Check-in

Users visit an eligible destination and complete the location-verification process.

### 2. Knowledge Quiz

Users answer questions based on verified tourism or historical information.

### 3. Observation Mission

Users identify or observe real architectural, cultural, natural or geographical features.

### 4. Exploration Mission

Users explore approved areas and complete defined objectives.

### 5. Discovery Challenge

Users learn about multiple related destinations or features.

### 6. Adventure Activity

Users participate in approved activities operated under appropriate safety conditions.

Mission types must be configurable. Not every destination needs every mission type.

## 10.6 Mission Journey

```text
Open Play
    ↓
Explore Available Missions
    ↓
Select Mission
    ↓
View Mission Details
    ↓
Review Requirements and Safety
    ↓
Start Mission
    ↓
Complete Required Activity
    ↓
Submit Completion
    ↓
Verification
    ↓
Mission Success / Pending / Failed
    ↓
Award Eligible XP or Badge
    ↓
Update Adventure Passport
```

## 10.7 Mission Status

| Status | Meaning |
|---|---|
| Locked | Requirements not satisfied |
| Available | Can be started |
| Active | In progress |
| Pending Verification | Submitted for validation |
| Completed | Successfully verified |
| Failed | Completion conditions not met |
| Expired | No longer available |
| Suspended | Temporarily disabled |

## 10.8 XP and Progression

The application must show:
- Total XP
- Current level
- XP required for next level
- Mission-based XP history
- Achievement progress

XP values and level thresholds must be configurable by the game system.

Users must not be required to purchase anything to complete ordinary core missions.

# 11. TIME TRAVELLER UX

## 11.1 Feature Purpose

Time Traveller is SANCHARA's signature historical storytelling experience.

It provides historical context and interpretation associated with real destinations.

It must not present fictional historical events, invented mysteries or imaginary characters as factual history.

## 11.2 User Experience

The experience may include:
- Historical timeline
- Historical photographs or archival images
- Architectural interpretation
- Cultural context
- Verified historical narratives
- Maps and geographical context
- Related destinations
- Knowledge questions

## 11.3 Time Traveller Journey

```text
Open Destination
    ↓
Select Time Traveller
    ↓
View Historical Introduction
    ↓
Explore Timeline
    ↓
Read / Listen to Available Story
    ↓
Explore Historical Visuals
    ↓
Answer Optional Knowledge Questions
    ↓
Complete Experience
    ↓
Receive Eligible Achievement
```

## 11.4 Content Classification

Historical content must be separated into clearly identified categories:

1. Documented History
2. Archaeological or Architectural Evidence
3. Religious Narratives
4. Folklore
5. Oral History
6. Interpretations and Scholarly Opinions

Each category must be labelled accurately.

Where historical interpretations differ, the interface should communicate the disagreement rather than present one interpretation as established fact.

## 11.5 Time Traveller Interface

Elements:
- Destination name
- Historical period
- Timeline navigation
- Story content
- Images and credits
- Audio controls, if available
- Source references
- Next section
- Return to destination

Any reconstructed visuals must be labelled as reconstructions or illustrations.

# 12. ADVENTURE PASSPORT UX

## 12.1 Purpose

The Adventure Passport records the user's exploration history and achievements.

It is the central collection and progression interface.

## 12.2 Passport Overview

Display:
- User name
- Profile image
- Total destinations visited
- Completed missions
- Total XP
- Current level
- Collected badges
- Discovery progress

## 12.3 Passport Sections

### A. Destination Collection

Shows destinations visited and verified.

### B. Mission Collection

Shows completed missions.

### C. Badge Collection

Shows earned achievements.

### D. Progression

Shows level and XP progress.

### E. Journey History

Shows the user's recorded exploration history.

## 12.4 Badge System

Each badge must contain:
- Badge ID
- Badge name
- Badge image
- Description
- Eligibility criteria
- Award date
- Associated mission or achievement

Badges must represent genuine, defined achievements.

## 12.5 Passport Interactions

Users can:
- View collected achievements.
- Explore incomplete collections.
- Open destination records.
- View mission history.
- Share eligible achievements.

# 13. CONNECT / SOCIAL MODULE UX

## 13.1 Purpose

Create a community layer around tourism exploration.

## 13.2 Main Sections

- Community Feed
- Shared Trips
- Shared Achievements
- User Contributions
- Group Exploration, where implemented

## 13.3 User Actions

Users may:
- Share completed missions.
- Share eligible destination visits.
- Share achievements.
- Submit tourism-related contributions.
- Report inappropriate content.

## 13.4 Content Moderation

All user-generated content must follow platform guidelines.

Moderation functions:
- Report content
- Review reports
- Remove prohibited content
- Restrict abusive accounts
- Manage public visibility

Location-sensitive personal information must not be exposed without explicit user permission.

Social features should be introduced progressively and must not delay the core tourism MVP.

# 14. STAY MODULE UX

## 14.1 Purpose

Help visitors discover accommodation and visitor-related services.

## 14.2 Accommodation Discovery

Categories may include:
- Hotels
- Resorts
- Homestays
- Other approved accommodation providers

## 14.3 Listing Details

Each listing may display:
- Business name
- Images
- Address
- Contact information
- Facilities
- Price information where verified
- Partner status
- Booking link
- Last verification date

## 14.4 Booking Behaviour

Where booking integration is available:
- Display the booking provider.
- Explain the booking process.
- Show applicable prices and conditions from the provider.
- Direct users to the authorised booking flow.

If direct booking is not implemented, provide a verified contact or external booking link.

SANCHARA must not imply that a booking has been confirmed when it has only redirected the user to another service.

# 15. USER PROFILE AND ACCOUNT UX

## 15.1 Profile Screen

Elements:
- Profile image
- Display name
- User ID
- Preferred language
- Current level
- XP
- Achievement summary
- Travel history

## 15.2 Account Settings

Sections:
- Edit Profile
- Language Preferences
- Notification Preferences
- Location Permissions
- Privacy Settings
- Account Security
- Help and Support
- Logout
- Account Deletion

## 15.3 Authentication

Supported authentication methods will be defined during technical implementation.

The interface should support:
- Registration
- Sign in
- Sign out
- Password recovery where applicable
- Account verification where applicable
- Guest-to-registered account transition

Account recovery and data synchronisation must be handled securely.

# 16. ADMIN AND TOURISM PARTNER UX

SANCHARA requires an operational interface in addition to its visitor-facing application.

## 16.1 Admin Operations Centre

Purpose:
Centralised management of destinations, content, missions, partners, users and platform operations.

### Admin Dashboard

Display:
- Registered users
- Active users
- Destination inventory
- Active missions
- Mission completion statistics
- Pending content approvals
- Partner listings
- Reported content
- System alerts

Statistics must be calculated from actual platform data.

## 16.2 Destination Management

Administrators can:
- Add destinations.
- Edit destination information.
- Assign categories.
- Add coordinates.
- Upload approved images.
- Add source references.
- Manage visitor information.
- Publish or unpublish destinations.

Every destination must pass the defined verification workflow before publication.

## 16.3 Circuit Builder

Purpose:
Create and manage Discovery Circuits.

Functions:
- Select destinations.
- Define destination sequence.
- Assign circuit category.
- Add descriptions.
- Attach maps and route information.
- Configure eligible missions.
- Preview circuit.
- Publish circuit.

Routes must be reviewed for geographical accuracy and visitor safety.

## 16.4 Mission Studio

Purpose:
Create and manage game missions.

Functions:
- Create mission.
- Select mission type.
- Associate destination.
- Define objectives.
- Configure verification.
- Set XP and badge rewards.
- Add source references.
- Add safety requirements.
- Preview mission.
- Publish or suspend mission.

## 16.5 Content Verification Workflow

```text
Content Submitted
    ↓
Initial Review
    ↓
Source Verification
    ↓
Geographical Verification
    ↓
Safety Review (where applicable)
    ↓
Approval / Rejection / Revision
    ↓
Publication
    ↓
Periodic Review
```

## 16.6 Tourism Partner Dashboard

Approved partners may manage:
- Business profile
- Contact information
- Approved images
- Service information
- Offers and promotions
- Booking links
- Listing status

Partner submissions must be reviewed before becoming publicly visible.

Partners must not be allowed to modify historical facts or verified destination content.

## 16.7 User and Moderation Management

Administrators can:
- View user accounts.
- Review user reports.
- Investigate suspicious mission activity.
- Moderate user-generated content.
- Suspend or restrict accounts where justified.
- Maintain moderation records.

All administrative actions must be permission-controlled and auditable.

# 17. SCREEN INVENTORY

The following screen inventory defines the main interface scope.

| ID | Module | Screen |
|---|---|---|
| UX-001 | Entry | Splash Screen |
| UX-002 | Entry | Introduction |
| UX-003 | Entry | Language Selection |
| UX-004 | Entry | Region Selection |
| UX-005 | Entry | Location Permission |
| UX-006 | Account | Sign In |
| UX-007 | Account | Registration |
| UX-008 | Discover | Discover Home |
| UX-009 | Discover | Search |
| UX-010 | Discover | Search Results |
| UX-011 | Discover | Categories |
| UX-012 | Discover | Category Results |
| UX-013 | Discover | Nearby Destinations |
| UX-014 | Discover | Discovery Circuits |
| UX-015 | Discover | Destination Details |
| UX-016 | Discover | Tourism Story |
| UX-017 | Map | Interactive Map |
| UX-018 | Map | Destination Preview |
| UX-019 | Map | Route Information |
| UX-020 | Trips | My Trips |
| UX-021 | Trips | Create Trip |
| UX-022 | Trips | Select Destinations |
| UX-023 | Trips | Itinerary |
| UX-024 | Trips | Trip Details |
| UX-025 | Play | Play Home |
| UX-026 | Play | Mission Listing |
| UX-027 | Play | Mission Details |
| UX-028 | Play | Mission Activity |
| UX-029 | Play | Mission Verification |
| UX-030 | Play | Mission Result |
| UX-031 | Play | Quiz |
| UX-032 | Play | Time Traveller |
| UX-033 | Passport | Passport Overview |
| UX-034 | Passport | Destination Collection |
| UX-035 | Passport | Mission Collection |
| UX-036 | Passport | Badge Collection |
| UX-037 | Passport | Progression |
| UX-038 | Social | Community Feed |
| UX-039 | Social | Shared Achievement |
| UX-040 | Social | User Contribution |
| UX-041 | Stay | Accommodation Listing |
| UX-042 | Stay | Accommodation Details |
| UX-043 | Account | User Profile |
| UX-044 | Account | Edit Profile |
| UX-045 | Account | Settings |
| UX-046 | Account | Privacy |
| UX-047 | Account | Help and Support |
| UX-048 | Safety | Report Content |
| UX-049 | Safety | Safety Information |

Administrative screens:

| ID | Module | Screen |
|---|---|---|
| ADM-001 | Admin | Operations Dashboard |
| ADM-002 | Admin | Destination Management |
| ADM-003 | Admin | Destination Editor |
| ADM-004 | Admin | Content Verification |
| ADM-005 | Admin | Circuit Builder |
| ADM-006 | Admin | Mission Studio |
| ADM-007 | Admin | Mission Editor |
| ADM-008 | Admin | User Management |
| ADM-009 | Admin | Moderation |
| ADM-010 | Admin | Partner Management |
| ADM-011 | Admin | Analytics |
| ADM-012 | Admin | Roles and Permissions |
| ADM-013 | Admin | Audit Logs |

This inventory is the functional screen scope. Individual screens may be combined or split during wireframing without changing their underlying requirements.

# 18. USER JOURNEY MAPS

## 18.1 First-Time User Journey

```text
Launch Application
    ↓
Understand SANCHARA
    ↓
Select Language
    ↓
Select Region
    ↓
Review Location Permission
    ↓
Explore as Guest or Register
    ↓
Discover Home
    ↓
Select Destination
    ↓
Explore Destination Information
    ↓
View Available Experiences
```

## 18.2 Destination Exploration Journey

```text
Discover Home
    ↓
Search / Category / Map
    ↓
Select Destination
    ↓
View Destination Details
    ↓
Explore Historical Information
    ↓
View Available Missions
    ↓
Add to Trip or Start Mission
```

## 18.3 Mission Completion Journey

```text
Play
    ↓
Select Mission
    ↓
Review Instructions
    ↓
Start Mission
    ↓
Complete Activity
    ↓
Submit
    ↓
Verification
    ↓
Receive Result
    ↓
Update XP and Passport
```

## 18.4 Trip Planning Journey

```text
Trips
    ↓
Create Trip
    ↓
Select Destinations
    ↓
Arrange Sequence
    ↓
Review Map
    ↓
Save Itinerary
    ↓
View Trip Details
```

## 18.5 Time Traveller Journey

```text
Destination Details
    ↓
Open Time Traveller
    ↓
Explore Historical Timeline
    ↓
Read Verified Historical Content
    ↓
View Historical Images
    ↓
Complete Optional Knowledge Activity
    ↓
Receive Eligible Achievement
```

# 19. UI DESIGN SYSTEM REQUIREMENTS

## 19.1 Visual Identity

The interface should communicate:
- Exploration
- Discovery
- Heritage
- Adventure
- Authenticity
- Modern technology

The design should balance tourism-oriented editorial layouts with clear game-progress indicators.

## 19.2 Visual Hierarchy

Primary emphasis:
- Destination imagery
- Destination names
- Primary actions
- Mission objectives
- Current progress

Secondary emphasis:
- Supporting descriptions
- Historical information
- Travel information
- Metadata
- Achievement details

## 19.3 Component Library

The design system should include reusable components:

### Navigation
- Bottom navigation
- Top app bar
- Back navigation
- Tab navigation

### Discovery
- Destination cards
- Category cards
- Search bar
- Filter chips
- Circuit cards
- Featured content cards

### Maps
- Destination markers
- Map preview cards
- Category filters
- Current-location indicator

### Gameplay
- Mission cards
- XP progress bar
- Level indicator
- Badge cards
- Mission status labels
- Quiz options
- Completion feedback

### Trips
- Trip cards
- Itinerary items
- Destination sequence controls
- Route information panels

### Content
- Story cards
- Timeline components
- Image galleries
- Source attribution
- Information labels

### Forms
- Text inputs
- Dropdowns
- Date selection
- Toggles
- Confirmation dialogs

### Feedback
- Loading indicators
- Empty states
- Error messages
- Success messages
- Permission prompts
- Offline indicators

# 20. INTERACTION AND SYSTEM STATES

Every major screen must account for the following states.

## 20.1 Loading State

Display an appropriate loading indicator while data is retrieved.

## 20.2 Empty State

Examples:
- No saved trips.
- No nearby destinations.
- No available missions.
- No collected badges.

Provide a relevant next action where possible.

## 20.3 Error State

Examples:
- Network failure.
- Location unavailable.
- Data loading failure.
- Authentication failure.
- Mission verification failure.

Errors must explain what happened and provide a recovery action when possible.

## 20.4 Offline State

The application must communicate when connectivity is unavailable.

Previously cached public information may be displayed where supported.

Actions requiring online validation must be marked as pending or unavailable until connectivity returns.

## 20.5 Permission Denied State

If users deny location or notification access:
- Explain which functionality is affected.
- Continue to provide unaffected functionality.
- Provide a route to system settings where appropriate.

## 20.6 Verification State

Mission verification must provide clear feedback:
- Submitted
- Under review
- Verified
- Rejected
- Retry available, where applicable

# 21. ACCESSIBILITY REQUIREMENTS

The interface should follow WCAG 2.2 AA principles where applicable.

Requirements:

- Adequate colour contrast.
- Readable typography.
- Screen-reader labels.
- Keyboard accessibility for web.
- Clear focus states.
- Touch targets suitable for mobile interaction.
- Alternative text for meaningful images.
- Captions or transcripts for relevant audio/video.
- Do not communicate status using colour alone.
- Avoid unnecessary motion and animation.
- Respect reduced-motion preferences.
- Support readable layouts across screen sizes.

# 22. MULTILINGUAL UX

Supported languages:

1. Marathi
2. English
3. Hindi

Requirements:
- Localise navigation labels.
- Localise buttons and system messages.
- Localise mission instructions.
- Support translated destination descriptions.
- Support language-specific historical content where available.
- Use appropriate fonts and text rendering.
- Avoid fixed-width layouts that break with longer translations.
- Preserve names and factual meanings across translations.

If a translation has not been verified, the interface must not present it as an approved translation.

# 23. TRUST, SAFETY AND CONTENT AUTHENTICITY

## 23.1 Tourism Information

All published destination information must have an identifiable source or verification record.

## 23.2 Historical Information

Clearly distinguish:
- Documented history
- Religious narratives
- Folklore
- Oral history
- Academic interpretations

## 23.3 Location Safety

- No missions requiring access to restricted locations.
- No unsafe climbing or entry into abandoned structures.
- No missions that encourage trespassing.
- No rewards that encourage dangerous behaviour.
- Clear safety instructions for adventure activities.

## 23.4 User Privacy

- Request only necessary permissions.
- Explain location usage.
- Provide account privacy controls.
- Do not expose personal location history publicly by default.
- Protect user authentication and personal data.

## 23.5 Reward Transparency

- Display mission requirements.
- Display reward conditions.
- Identify sponsored rewards.
- Explain redemption restrictions.
- Do not imply a reward is guaranteed when availability is conditional.

# 24. RESPONSIVE UX ARCHITECTURE

SANCHARA is intended for Android, iOS and Web.

## Mobile Application

Primary focus:
- Location-based exploration
- Interactive map
- Mission completion
- Camera and location interactions where required
- Passport and achievements
- Trip planning

## Web Application

Primary focus:
- Tourism discovery
- Destination information
- Trip planning
- User account management
- Administrative operations
- Tourism partner management

The web experience must adapt to desktop and tablet layouts.

Administrative interfaces should prioritise desktop usability.

# 25. MVP UX PRIORITISATION

Not every module should be developed simultaneously.

## Phase 1 – Core Tourism and Gameplay MVP

Priority: Essential

- Onboarding
- Language selection
- Guest access and registration
- Discover Home
- Destination search
- Tourism categories
- Destination details
- Interactive map
- Destination markers
- Basic trip planning
- Mission listing
- Mission details
- Location check-in
- Factual quizzes
- XP and progression
- Adventure Passport
- Basic admin dashboard
- Destination and mission management

## Phase 2 – Enhanced Experience

Priority: After MVP validation

- Time Traveller
- Discovery Circuits
- Advanced itinerary features
- More mission types
- Badge collections
- Tourism partner dashboard
- Accommodation discovery
- Verified offers
- Additional content languages

## Phase 3 – Community and Expansion

Priority: Scalable growth

- Group exploration
- Social community
- User contributions
- Advanced analytics
- Additional city and district support
- More partner integrations
- Advanced personalisation
- Additional adventure experiences

AR/VR and other advanced immersive features should be evaluated separately based on user validation, technical feasibility and development cost.

# 26. UX ANALYTICS AND SUCCESS METRICS

The application should measure user experience and tourism engagement.

## Acquisition
- Application installations
- Registration completion
- Guest-to-registered conversion

## Engagement
- Daily active users
- Monthly active users
- Session duration
- Destinations viewed
- Search usage
- Map interactions

## Tourism Exploration
- Destination detail views
- Saved destinations
- Trips created
- Circuit views
- Verified destination visits

## Gameplay
- Missions started
- Missions completed
- Mission abandonment
- Quiz completion
- XP earned
- Badges collected

## Retention
- Day 1 retention
- Day 7 retention
- Day 30 retention
- Repeat destination discovery

## Business
- Partner listing engagement
- Offer views
- Referral clicks
- Booking referrals, where integrated
- Sponsored mission performance

Analytics must respect user privacy and applicable data-protection requirements.

# 27. UX AND TECHNICAL HANDOFF

The UX design must provide sufficient information for frontend and backend implementation.

## Designer Deliverables

- Information architecture diagram
- User flow diagrams
- Wireframes
- High-fidelity UI screens
- Responsive layouts
- Design system
- Reusable component library
- Interaction prototypes
- Empty, loading and error states
- Accessibility specifications
- Design handoff documentation

## Developer Requirements

Every screen should specify:
- Screen ID
- Screen name
- Purpose
- Entry points
- Exit points
- UI components
- Data requirements
- User actions
- API dependencies
- Loading behaviour
- Error behaviour
- Permission requirements
- Analytics events

## Data Dependencies

The UX depends on the following data domains:

- Users
- Profiles
- Languages
- Regions
- Destinations
- Categories
- Destination media
- Sources and references
- Geographic coordinates
- Routes
- Discovery Circuits
- Trips
- Itinerary items
- Missions
- Mission submissions
- Mission verification
- XP transactions
- Levels
- Badges
- Passport records
- Partners
- Offers
- User contributions
- Reports
- Notifications

The technical architecture defines the actual database schema, APIs and business rules.

# 28. DESIGN ACCEPTANCE CRITERIA

The UX architecture is ready for detailed UI design when:

1. All primary navigation destinations are defined.
2. All core user journeys are documented.
3. Main screens have clear purposes and entry/exit paths.
4. Destination discovery is connected to the map.
5. Missions are connected to destinations and user progress.
6. Mission verification behaviour is defined.
7. XP and Passport updates are accounted for.
8. Historical content is clearly classified and sourced.
9. Permission-denied and offline states are documented.
10. Admin workflows are defined.
11. The experience supports Marathi, English and Hindi.
12. The mobile and web responsibilities are defined.
13. MVP features are separated from future features.
14. Safety and privacy requirements are documented.
15. The developer handoff contains the necessary screen and data dependencies.

# 29. FINAL UX ARCHITECTURE SUMMARY

SANCHARA's UX is structured around five primary navigation areas:

**Discover | Map | Trips | Social | Passport**

These five areas connect to the wider product modules:

- Discover provides destination discovery.
- Map provides geographical exploration.
- Trips provides journey planning.
- Play provides gamified destination experiences.
- Time Traveller provides historical storytelling.
- Stay provides accommodation discovery.
- Connect provides social and community experiences.
- Adventure Passport records user progress and achievements.
- Trust & Safety protects the authenticity and reliability of the platform.

The administrative system provides the operational foundation through:

- Operations Centre
- Destination Management
- Circuit Builder
- Mission Studio
- Content Verification
- Tourism Partner Management
- User Management
- Moderation
- Analytics

The first release focuses on a practical, testable tourism and gameplay experience for Kolhapur District.

The architecture must support future expansion without requiring a complete redesign of the navigation, content structure or core gameplay system.

**END OF UX_ARCHITECTURE.md**
