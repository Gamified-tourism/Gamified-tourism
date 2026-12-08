# SANCHARA
# DATABASE_SCHEMA.md

**Product:** SANCHARA – Gamified Tourism Platform  
**Database:** PostgreSQL  
**Geospatial Extension:** PostGIS  
**Architecture:** Relational Database  
**Primary Key Strategy:** UUID  
**API Architecture:** REST API  
**Initial Deployment Region:** Kolhapur District, Maharashtra, India  
**Schema Version:** 1.0  
**Status:** Proposed Database Specification

---

# 1. DOCUMENT PURPOSE

This document defines the database architecture and schema for SANCHARA.

It translates the Technical Architecture into an implementable relational database structure.

It specifies:

- Database design principles.
- PostgreSQL configuration.
- PostGIS integration.
- Entity relationships.
- Table definitions.
- Column names and data types.
- Primary and foreign keys.
- Unique constraints.
- Check constraints.
- Indexing strategy.
- Mission and XP transactions.
- User progression.
- Destination management.
- Historical content.
- Trip management.
- Partner management.
- Administrative operations.
- Data security.
- Database migration strategy.
- Initial seed data.

This document will serve as a technical reference for backend developers, database developers and software architects.

# 2. DATABASE DESIGN OBJECTIVES

The database must:

1. Support multiple cities, districts and states.
2. Store tourism destinations and their geographical coordinates.
3. Support location-based missions and check-ins.
4. Manage user profiles and preferences.
5. Record mission progress and completion.
6. Maintain accurate XP transactions.
7. Support levels, achievements and badges.
8. Maintain the Adventure Passport.
9. Store historical stories and timelines.
10. Support trip planning and Discovery Circuits.
11. Manage tourism partners and offers.
12. Support multilingual tourism information.
13. Provide administrative and content approval workflows.
14. Maintain audit records.
15. Support future scalability.

# 3. DATABASE TECHNOLOGY

## 3.1 Primary Database

PostgreSQL.

## 3.2 Required Extensions

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;
CREATE EXTENSION IF NOT EXISTS postgis;
```

- `pgcrypto`: UUID generation and cryptographic functions where required.
- `postgis`: Geographic and spatial operations.

Extension availability depends on the selected database hosting provider.

## 3.3 Naming Conventions

| Database Element | Convention | Example |
|---|---|---|
| Tables | Plural snake_case | destinations |
| Columns | snake_case | created_at |
| Primary Keys | id | UUID |
| Foreign Keys | referenced_table_id | user_id |
| Indexes | idx_table_column | idx_destinations_region_id |
| Unique Constraints | uq_table_columns | uq_users_email |
| Check Constraints | chk_table_rule | chk_users_status |
| Boolean Columns | is_ prefix | is_active |
| Timestamps | created_at, updated_at | TIMESTAMPTZ |

## 3.4 Common Data Types

| Type | Purpose |
|---|---|
| UUID | Unique identifiers |
| VARCHAR | Short text |
| TEXT | Long text |
| INTEGER | Whole numbers |
| BIGINT | Large integer values |
| NUMERIC | Precise decimal values |
| BOOLEAN | True/false |
| DATE | Calendar date |
| TIMESTAMPTZ | Timestamp with time zone |
| JSONB | Flexible structured data |
| GEOGRAPHY | Geographic coordinates |
| BYTEA | Binary data, only where necessary |

# 4. DATABASE ARCHITECTURE

The database is divided into functional domains.

```text
SANCHARA DATABASE
│
├── 01. USER MANAGEMENT
│   ├── users
│   ├── user_profiles
│   ├── user_preferences
│   ├── roles
│   ├── permissions
│   ├── user_roles
│   └── role_permissions
│
├── 02. TOURISM MANAGEMENT
│   ├── regions
│   ├── destination_categories
│   ├── destinations
│   ├── destination_translations
│   ├── destination_media
│   ├── destination_facilities
│   └── destination_sources
│
├── 03. DISCOVERY CIRCUITS
│   ├── circuits
│   ├── circuit_translations
│   └── circuit_destinations
│
├── 04. TRIP MANAGEMENT
│   ├── trips
│   ├── trip_destinations
│   └── trip_notes
│
├── 05. GAME MANAGEMENT
│   ├── missions
│   ├── mission_translations
│   ├── mission_requirements
│   ├── user_missions
│   ├── mission_submissions
│   └── mission_verifications
│
├── 06. GAME PROGRESSION
│   ├── levels
│   ├── xp_transactions
│   ├── badges
│   ├── user_badges
│   ├── achievements
│   └── user_achievements
│
├── 07. ADVENTURE PASSPORT
│   ├── passport_records
│   ├── visited_destinations
│   └── passport_events
│
├── 08. TIME TRAVELLER
│   ├── historical_periods
│   ├── historical_stories
│   ├── story_translations
│   ├── historical_timeline_events
│   ├── historical_media
│   └── historical_sources
│
├── 09. PARTNER MANAGEMENT
│   ├── partners
│   ├── partner_users
│   ├── partner_listings
│   ├── partner_offers
│   └── partner_referrals
│
├── 10. NOTIFICATIONS
│   ├── notifications
│   └── notification_preferences
│
├── 11. USER CONTRIBUTIONS
│   ├── user_submissions
│   ├── user_reports
│   └── moderation_actions
│
└── 12. SYSTEM ADMINISTRATION
    ├── audit_logs
    ├── analytics_events
    └── content_versions
```

# 5. COMMON DATABASE RULES

## 5.1 UUID Strategy

All major entities use UUID primary keys.

Example:

```sql
id UUID PRIMARY KEY DEFAULT gen_random_uuid()
```

## 5.2 Timestamps

Use `TIMESTAMPTZ` for timestamps.

Standard fields:

```sql
created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
```

The backend must update `updated_at` whenever a record changes.

## 5.3 Soft Deletion

For records that need recoverability, use:

```sql
deleted_at TIMESTAMPTZ NULL
```

Do not apply soft deletion indiscriminately to transaction and audit tables.

## 5.4 Status Management

Use controlled status values.

Status transitions must be validated by backend business logic.

## 5.5 Referential Integrity

Use foreign keys to protect relationships.

Deletion behaviour must be defined carefully:

- `RESTRICT` for important referenced records.
- `CASCADE` only for dependent records where deletion is safe.
- `SET NULL` for optional relationships.

# 6. USER MANAGEMENT DATABASE

## 6.1 users

Stores primary account information.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Unique user ID |
| email | VARCHAR(255) | UNIQUE, NULL allowed | Email |
| phone_number | VARCHAR(20) | UNIQUE, NULL allowed | Mobile number |
| password_hash | TEXT | NULL allowed for external authentication | Password hash |
| auth_provider | VARCHAR(30) | NOT NULL | Authentication provider |
| provider_subject | VARCHAR(255) | NULL | External provider identifier |
| status | VARCHAR(20) | NOT NULL | Account status |
| email_verified_at | TIMESTAMPTZ | NULL | Email verification |
| phone_verified_at | TIMESTAMPTZ | NULL | Phone verification |
| last_login_at | TIMESTAMPTZ | NULL | Last login |
| created_at | TIMESTAMPTZ | NOT NULL | Account creation |
| updated_at | TIMESTAMPTZ | NOT NULL | Last update |
| deleted_at | TIMESTAMPTZ | NULL | Account deletion timestamp |

Recommended constraints:

- At least one usable login identity must be associated with the account.
- Email and phone uniqueness must be enforced appropriately.
- External authentication identifiers must be unique per provider.
- Passwords must never be stored in plain text.

Account status:

- active
- suspended
- pending_verification
- deleted

Authentication provider examples:

- email
- phone_otp
- google
- apple

The authentication provider list must be controlled by backend validation.

## 6.2 user_profiles

Stores public and personal profile information.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Profile ID |
| user_id | UUID | FK, UNIQUE | User reference |
| display_name | VARCHAR(100) | NOT NULL | Display name |
| username | VARCHAR(40) | UNIQUE, NULL | Public username |
| profile_image_key | TEXT | NULL | Storage object key |
| bio | VARCHAR(300) | NULL | Profile description |
| date_of_birth | DATE | NULL | Date of birth, if needed |
| created_at | TIMESTAMPTZ | NOT NULL | Creation |
| updated_at | TIMESTAMPTZ | NOT NULL | Update |

Privacy-sensitive fields must not be exposed through public profile APIs.

## 6.3 user_preferences

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Preference ID |
| user_id | UUID | FK, UNIQUE | User reference |
| language_code | VARCHAR(10) | NOT NULL | Preferred language |
| theme | VARCHAR(20) | NOT NULL | App theme |
| distance_unit | VARCHAR(10) | NOT NULL | km or miles |
| location_enabled | BOOLEAN | NOT NULL | Location preference |
| push_enabled | BOOLEAN | NOT NULL | Push preference |
| email_enabled | BOOLEAN | NOT NULL | Email preference |
| created_at | TIMESTAMPTZ | NOT NULL | Creation |
| updated_at | TIMESTAMPTZ | NOT NULL | Update |

Default language: `mr` or `en`, based on onboarding selection.

Supported initial languages:

- mr – Marathi
- en – English
- hi – Hindi

## 6.4 roles

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Role ID |
| name | VARCHAR(50) | UNIQUE, NOT NULL | Role name |
| description | TEXT | NULL | Role description |
| created_at | TIMESTAMPTZ | NOT NULL | Creation |

Initial roles:

- guest
- user
- premium_user
- tourism_partner
- content_contributor
- content_reviewer
- administrator
- super_administrator

Guest access may be implemented as an application state rather than a permanent database role.

## 6.5 permissions

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Permission ID |
| permission_key | VARCHAR(100) | UNIQUE | Permission identifier |
| description | TEXT | NULL | Permission description |

Examples:

- destination.create
- destination.edit
- destination.publish
- mission.create
- mission.approve
- partner.manage
- user.suspend
- analytics.view
- audit.view

## 6.6 user_roles

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| user_id | UUID | FK | User reference |
| role_id | UUID | FK | Role reference |
| assigned_by | UUID | FK, NULL | Assigning administrator |
| assigned_at | TIMESTAMPTZ | NOT NULL | Assignment time |

Primary key: `(user_id, role_id)`.

## 6.7 role_permissions

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| role_id | UUID | FK | Role |
| permission_id | UUID | FK | Permission |

Primary key: `(role_id, permission_id)`.

# 7. REGION AND TOURISM DATABASE

## 7.1 regions

Stores the geographical hierarchy.

Supports:

- Country
- State
- District
- City
- Town
- Village
- Other approved geographical areas

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Region ID |
| parent_region_id | UUID | FK, NULL | Parent region |
| name | VARCHAR(150) | NOT NULL | Region name |
| region_type | VARCHAR(30) | NOT NULL | Geographic type |
| state_code | VARCHAR(10) | NULL | State code where applicable |
| country_code | CHAR(2) | NOT NULL | ISO country code |
| center_location | GEOGRAPHY(Point,4326) | NULL | Geographic centre |
| boundary | GEOMETRY(MultiPolygon,4326) | NULL | Optional boundary |
| is_active | BOOLEAN | NOT NULL | Active status |
| created_at | TIMESTAMPTZ | NOT NULL | Creation |
| updated_at | TIMESTAMPTZ | NOT NULL | Update |

Region relationships:

- Maharashtra belongs to India.
- Kolhapur District belongs to Maharashtra.
- Kolhapur City belongs to Kolhapur District.

A region hierarchy must not contain circular parent relationships.

## 7.2 destination_categories

Stores tourism destination categories.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Category ID |
| parent_category_id | UUID | FK, NULL | Parent category |
| name | VARCHAR(100) | NOT NULL | Category name |
| slug | VARCHAR(120) | UNIQUE | URL identifier |
| description | TEXT | NULL | Description |
| icon_key | VARCHAR(100) | NULL | UI icon identifier |
| sort_order | INTEGER | NOT NULL | Display order |
| is_active | BOOLEAN | NOT NULL | Active status |
| created_at | TIMESTAMPTZ | NOT NULL | Creation |

Suggested categories:

- Historical Places
- Forts
- Temples
- Religious Sites
- Natural Attractions
- Lakes
- Waterfalls
- Wildlife and Biodiversity
- Museums
- Architecture
- Cultural Experiences
- Local Markets
- Food Experiences
- Adventure Activities
- Heritage Villages

## 7.3 destinations

Stores tourism destination information.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Destination ID |
| region_id | UUID | FK | Region reference |
| category_id | UUID | FK | Main category |
| name | VARCHAR(200) | NOT NULL | Destination name |
| slug | VARCHAR(220) | UNIQUE | URL identifier |
| short_description | VARCHAR(500) | NULL | Short description |
| description | TEXT | NULL | Full description |
| address | TEXT | NULL | Address |
| location | GEOGRAPHY(Point,4326) | NOT NULL | Geographic coordinates |
| geofence_radius_m | INTEGER | NULL | Configured check-in radius |
| elevation_m | NUMERIC(8,2) | NULL | Elevation where verified |
| visitor_information | JSONB | NULL | Visitor information |
| safety_information | TEXT | NULL | Safety instructions |
| accessibility_information | TEXT | NULL | Accessibility details |
| publication_status | VARCHAR(30) | NOT NULL | Publication status |
| verified_at | TIMESTAMPTZ | NULL | Last verification |
| created_by | UUID | FK | Creator |
| approved_by | UUID | FK, NULL | Approver |
| created_at | TIMESTAMPTZ | NOT NULL | Creation |
| updated_at | TIMESTAMPTZ | NOT NULL | Update |
| deleted_at | TIMESTAMPTZ | NULL | Soft deletion |

Publication status:

- draft
- submitted
- under_review
- revision_required
- approved
- published
- suspended
- archived

Important rules:

- Every published destination must have verified geographical coordinates.
- Coordinates must be stored consistently.
- A destination must not be published without required content approval.
- A geofence radius must be positive and within an administratively approved range.
- Visitor information must be date-verified when time-sensitive.

## 7.4 destination_translations

Stores translated destination content.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Translation ID |
| destination_id | UUID | FK | Destination |
| language_code | VARCHAR(10) | NOT NULL | Language |
| name | VARCHAR(200) | NOT NULL | Translated name |
| short_description | VARCHAR(500) | NULL | Short description |
| description | TEXT | NULL | Full description |
| visitor_information | TEXT | NULL | Visitor details |
| safety_information | TEXT | NULL | Safety content |
| translation_status | VARCHAR(30) | NOT NULL | Review status |
| reviewed_by | UUID | FK, NULL | Reviewer |
| reviewed_at | TIMESTAMPTZ | NULL | Review timestamp |
| updated_at | TIMESTAMPTZ | NOT NULL | Update |

Unique constraint:

`(destination_id, language_code)`

## 7.5 destination_media

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Media ID |
| destination_id | UUID | FK | Destination |
| media_type | VARCHAR(20) | NOT NULL | Image, audio or video |
| storage_key | TEXT | NOT NULL | Object storage key |
| thumbnail_key | TEXT | NULL | Thumbnail key |
| alt_text | VARCHAR(300) | NULL | Accessibility text |
| caption | TEXT | NULL | Caption |
| attribution | TEXT | NULL | Creator or source |
| usage_rights | VARCHAR(50) | NOT NULL | Usage classification |
| display_order | INTEGER | NOT NULL | Display order |
| is_primary | BOOLEAN | NOT NULL | Primary media |
| publication_status | VARCHAR(20) | NOT NULL | Media status |
| created_at | TIMESTAMPTZ | NOT NULL | Creation |

Usage-rights examples:

- owned
- licensed
- public_domain
- permission_granted
- restricted

Store file references rather than large binary files.

## 7.6 destination_facilities

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Facility ID |
| destination_id | UUID | FK | Destination |
| facility_type | VARCHAR(60) | NOT NULL | Facility type |
| description | TEXT | NULL | Details |
| availability_status | VARCHAR(30) | NULL | Availability |
| verified_at | TIMESTAMPTZ | NULL | Last verification |

Possible facility types:

- parking
- washroom
- drinking_water
- food
- wheelchair_access
- information_center
- accommodation
- public_transport

## 7.7 destination_sources

Stores source references and verification information.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Source ID |
| destination_id | UUID | FK | Destination |
| source_title | VARCHAR(300) | NOT NULL | Source title |
| source_url | TEXT | NULL | Source URL |
| source_type | VARCHAR(50) | NOT NULL | Source classification |
| publisher | VARCHAR(200) | NULL | Publisher |
| published_date | DATE | NULL | Publication date |
| accessed_at | TIMESTAMPTZ | NOT NULL | Access timestamp |
| verification_notes | TEXT | NULL | Verification notes |

Source types:

- government
- academic
- archaeological
- official_website
- publication
- field_survey
- other

# 8. DISCOVERY CIRCUITS DATABASE

## 8.1 circuits

Stores curated destination journeys.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Circuit ID |
| region_id | UUID | FK | Region |
| title | VARCHAR(200) | NOT NULL | Circuit title |
| slug | VARCHAR(220) | UNIQUE | URL identifier |
| description | TEXT | NULL | Description |
| estimated_duration_minutes | INTEGER | NULL | Estimated duration |
| travel_mode | VARCHAR(30) | NULL | Travel mode |
| difficulty | VARCHAR(20) | NULL | Difficulty |
| publication_status | VARCHAR(30) | NOT NULL | Status |
| created_at | TIMESTAMPTZ | NOT NULL | Creation |
| updated_at | TIMESTAMPTZ | NOT NULL | Update |

## 8.2 circuit_translations

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Translation ID |
| circuit_id | UUID | FK | Circuit |
| language_code | VARCHAR(10) | NOT NULL | Language |
| title | VARCHAR(200) | NOT NULL | Translated title |
| description | TEXT | NULL | Translated description |

Unique constraint: `(circuit_id, language_code)`.

## 8.3 circuit_destinations

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Record ID |
| circuit_id | UUID | FK | Circuit |
| destination_id | UUID | FK | Destination |
| sequence_number | INTEGER | NOT NULL | Stop order |
| visit_duration_minutes | INTEGER | NULL | Suggested visit duration |
| notes | TEXT | NULL | Visit notes |

Unique constraints:

- `(circuit_id, destination_id)`
- `(circuit_id, sequence_number)`

# 9. TRIP MANAGEMENT DATABASE

## 9.1 trips

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Trip ID |
| user_id | UUID | FK | User |
| region_id | UUID | FK, NULL | Region |
| trip_name | VARCHAR(150) | NOT NULL | Trip name |
| start_date | DATE | NULL | Start date |
| end_date | DATE | NULL | End date |
| travel_mode | VARCHAR(30) | NULL | Travel mode |
| status | VARCHAR(20) | NOT NULL | Trip status |
| created_at | TIMESTAMPTZ | NOT NULL | Creation |
| updated_at | TIMESTAMPTZ | NOT NULL | Update |

Trip status:

- draft
- planned
- completed
- cancelled

## 9.2 trip_destinations

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Record ID |
| trip_id | UUID | FK | Trip |
| destination_id | UUID | FK | Destination |
| sequence_number | INTEGER | NOT NULL | Order |
| planned_visit_date | DATE | NULL | Planned date |
| notes | TEXT | NULL | Notes |
| created_at | TIMESTAMPTZ | NOT NULL | Creation |

Unique constraint: `(trip_id, sequence_number)`.

A destination may appear in more than one trip.

## 9.3 trip_notes

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Note ID |
| trip_id | UUID | FK | Trip |
| user_id | UUID | FK | Author |
| note | TEXT | NOT NULL | Note |
| created_at | TIMESTAMPTZ | NOT NULL | Creation |
| updated_at | TIMESTAMPTZ | NOT NULL | Update |

The backend must verify that the author owns or is authorised to edit the trip.

# 10. GAME MANAGEMENT DATABASE

## 10.1 missions

Stores mission definitions.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Mission ID |
| destination_id | UUID | FK, NULL | Associated destination |
| region_id | UUID | FK | Region |
| title | VARCHAR(200) | NOT NULL | Mission title |
| slug | VARCHAR(220) | UNIQUE | URL identifier |
| description | TEXT | NOT NULL | Description |
| mission_type | VARCHAR(40) | NOT NULL | Mission type |
| difficulty | VARCHAR(20) | NOT NULL | Difficulty |
| base_xp | INTEGER | NOT NULL | XP reward |
| verification_method | VARCHAR(40) | NOT NULL | Verification type |
| max_completions_per_user | INTEGER | NOT NULL | Completion limit |
| starts_at | TIMESTAMPTZ | NULL | Availability start |
| ends_at | TIMESTAMPTZ | NULL | Availability end |
| is_repeatable | BOOLEAN | NOT NULL | Repeatability |
| safety_instructions | TEXT | NULL | Safety information |
| publication_status | VARCHAR(30) | NOT NULL | Status |
| created_by | UUID | FK | Creator |
| approved_by | UUID | FK, NULL | Approver |
| created_at | TIMESTAMPTZ | NOT NULL | Creation |
| updated_at | TIMESTAMPTZ | NOT NULL | Update |

Mission types:

- exploration
- location_checkin
- quiz
- photo_challenge
- historical_discovery
- cultural_experience
- nature_observation
- circuit_challenge
- special_event

Verification methods:

- gps
- quiz
- manual_review
- approved_submission
- combined

Important rule:

XP values must be non-negative. Reward values must be defined and approved before publication.

## 10.2 mission_translations

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Translation ID |
| mission_id | UUID | FK | Mission |
| language_code | VARCHAR(10) | NOT NULL | Language |
| title | VARCHAR(200) | NOT NULL | Translated title |
| description | TEXT | NOT NULL | Description |
| instructions | TEXT | NULL | Instructions |
| safety_instructions | TEXT | NULL | Safety information |
| translation_status | VARCHAR(30) | NOT NULL | Review status |

Unique constraint: `(mission_id, language_code)`.

## 10.3 mission_requirements

Stores mission-specific conditions.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Requirement ID |
| mission_id | UUID | FK | Mission |
| requirement_type | VARCHAR(40) | NOT NULL | Requirement type |
| configuration | JSONB | NOT NULL | Structured settings |
| sequence_number | INTEGER | NOT NULL | Requirement order |
| is_mandatory | BOOLEAN | NOT NULL | Mandatory flag |

Examples:

- Location radius.
- Quiz question count.
- Minimum correct answers.
- Required image submission.
- Manual review.
- Required destination sequence.

The backend must validate JSONB configuration against an approved schema for each requirement type.

## 10.4 user_missions

Stores mission participation and progress.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | User mission ID |
| user_id | UUID | FK | User |
| mission_id | UUID | FK | Mission |
| status | VARCHAR(30) | NOT NULL | Progress status |
| started_at | TIMESTAMPTZ | NULL | Start time |
| completed_at | TIMESTAMPTZ | NULL | Completion time |
| attempt_count | INTEGER | NOT NULL | Attempts |
| created_at | TIMESTAMPTZ | NOT NULL | Creation |
| updated_at | TIMESTAMPTZ | NOT NULL | Update |

Statuses:

- available
- in_progress
- submitted
- pending_verification
- completed
- rejected
- expired

The backend must enforce repeatability and completion limits.

## 10.5 mission_submissions

Stores user mission submissions.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Submission ID |
| user_mission_id | UUID | FK | User mission |
| submission_type | VARCHAR(40) | NOT NULL | Submission type |
| submission_data | JSONB | NULL | Structured submission |
| media_storage_key | TEXT | NULL | Media reference |
| submitted_at | TIMESTAMPTZ | NOT NULL | Submission time |
| status | VARCHAR(30) | NOT NULL | Submission status |

Sensitive location data should not be placed indiscriminately inside generic JSONB fields. Store it in a dedicated, access-controlled table.

## 10.6 mission_verifications

Stores verification results.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Verification ID |
| submission_id | UUID | FK | Submission |
| verification_method | VARCHAR(40) | NOT NULL | Verification method |
| verification_status | VARCHAR(30) | NOT NULL | Result |
| verified_by | UUID | FK, NULL | Reviewer |
| verification_notes | TEXT | NULL | Notes |
| verified_at | TIMESTAMPTZ | NULL | Verification time |
| verification_metadata | JSONB | NULL | Non-sensitive verification data |

Verification statuses:

- pending
- approved
- rejected
- requires_review

# 11. LOCATION CHECK-IN DATABASE

## 11.1 location_checkins

Stores dedicated location check-in records.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Check-in ID |
| user_id | UUID | FK | User |
| destination_id | UUID | FK | Destination |
| submission_id | UUID | FK, UNIQUE | Related submission |
| reported_location | GEOGRAPHY(Point,4326) | NULL | Submitted coordinates |
| reported_accuracy_m | NUMERIC(8,2) | NULL | Reported accuracy |
| distance_to_destination_m | NUMERIC(10,2) | NULL | Calculated distance |
| device_timestamp | TIMESTAMPTZ | NULL | Device timestamp |
| received_at | TIMESTAMPTZ | NOT NULL | Server receipt time |
| verification_status | VARCHAR(30) | NOT NULL | Verification result |
| risk_flags | JSONB | NULL | Fraud indicators |

Location retention must be limited to the operational purpose and disclosed in the privacy policy.

Do not expose raw check-in coordinates publicly.

# 12. GAME PROGRESSION DATABASE

## 12.1 levels

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Level ID |
| level_number | INTEGER | UNIQUE, NOT NULL | Level number |
| level_name | VARCHAR(100) | NOT NULL | Level title |
| xp_required_total | BIGINT | NOT NULL | Total XP threshold |
| description | TEXT | NULL | Description |
| icon_key | VARCHAR(100) | NULL | Icon identifier |
| is_active | BOOLEAN | NOT NULL | Active status |

Level thresholds must increase strictly with level number.

## 12.2 xp_transactions

Stores all XP additions, adjustments and reversals.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Transaction ID |
| user_id | UUID | FK | User |
| mission_id | UUID | FK, NULL | Mission |
| submission_id | UUID | FK, NULL | Submission |
| amount | INTEGER | NOT NULL | XP amount |
| transaction_type | VARCHAR(30) | NOT NULL | Transaction type |
| idempotency_key | VARCHAR(150) | UNIQUE | Duplicate prevention |
| description | TEXT | NULL | Transaction details |
| created_at | TIMESTAMPTZ | NOT NULL | Transaction time |

Transaction types:

- mission_reward
- achievement_reward
- event_reward
- admin_adjustment
- reversal

Rules:

- XP is calculated by the backend.
- XP transactions are recorded in a ledger.
- Duplicate rewards are prevented.
- Corrections use compensating transactions.
- User balances are derived from transactions or maintained through a carefully synchronised balance projection.

## 12.3 badges

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Badge ID |
| name | VARCHAR(120) | NOT NULL | Badge name |
| slug | VARCHAR(140) | UNIQUE | Identifier |
| description | TEXT | NULL | Description |
| icon_key | VARCHAR(100) | NULL | Badge icon |
| badge_category | VARCHAR(50) | NOT NULL | Category |
| criteria | JSONB | NOT NULL | Unlock conditions |
| is_active | BOOLEAN | NOT NULL | Active status |
| created_at | TIMESTAMPTZ | NOT NULL | Creation |

## 12.4 user_badges

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Record ID |
| user_id | UUID | FK | User |
| badge_id | UUID | FK | Badge |
| earned_at | TIMESTAMPTZ | NOT NULL | Award time |
| source_event_id | UUID | NULL | Triggering event |

Unique constraint: `(user_id, badge_id)` unless repeatable badge behaviour is explicitly designed.

## 12.5 achievements

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Achievement ID |
| title | VARCHAR(150) | NOT NULL | Title |
| slug | VARCHAR(170) | UNIQUE | Identifier |
| description | TEXT | NULL | Description |
| achievement_type | VARCHAR(50) | NOT NULL | Achievement type |
| criteria | JSONB | NOT NULL | Conditions |
| xp_reward | INTEGER | NOT NULL | Reward |
| is_active | BOOLEAN | NOT NULL | Active status |

## 12.6 user_achievements

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Record ID |
| user_id | UUID | FK | User |
| achievement_id | UUID | FK | Achievement |
| progress_value | NUMERIC(12,2) | NOT NULL | Current progress |
| completed_at | TIMESTAMPTZ | NULL | Completion time |
| updated_at | TIMESTAMPTZ | NOT NULL | Last update |

Unique constraint: `(user_id, achievement_id)`.

# 13. ADVENTURE PASSPORT DATABASE

## 13.1 passport_records

Stores user passport summaries.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Passport ID |
| user_id | UUID | FK, UNIQUE | User |
| total_verified_visits | INTEGER | NOT NULL | Visit count |
| total_completed_missions | INTEGER | NOT NULL | Mission count |
| total_xp | BIGINT | NOT NULL | XP balance projection |
| current_level_id | UUID | FK, NULL | Current level |
| created_at | TIMESTAMPTZ | NOT NULL | Creation |
| updated_at | TIMESTAMPTZ | NOT NULL | Update |

These summary values are derived or synchronised from authoritative records. They must not be independently editable by the client.

## 13.2 visited_destinations

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Visit ID |
| user_id | UUID | FK | User |
| destination_id | UUID | FK | Destination |
| verification_id | UUID | FK, NULL | Verification reference |
| visit_type | VARCHAR(30) | NOT NULL | Visit classification |
| first_verified_visit_at | TIMESTAMPTZ | NOT NULL | Verified visit time |
| last_verified_visit_at | TIMESTAMPTZ | NULL | Latest verified visit |
| visit_count | INTEGER | NOT NULL | Verified visits |

Unique constraint: `(user_id, destination_id)` for the summary record.

A verified visit must be linked to a valid verification record.

## 13.3 passport_events

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Event ID |
| user_id | UUID | FK | User |
| event_type | VARCHAR(50) | NOT NULL | Event type |
| reference_id | UUID | NULL | Related record |
| event_data | JSONB | NULL | Additional event details |
| created_at | TIMESTAMPTZ | NOT NULL | Event time |

# 14. TIME TRAVELLER DATABASE

## 14.1 historical_periods

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Period ID |
| name | VARCHAR(150) | NOT NULL | Historical period |
| start_year | INTEGER | NULL | Approximate start |
| end_year | INTEGER | NULL | Approximate end |
| description | TEXT | NULL | Description |
| chronology_notes | TEXT | NULL | Dating qualifications |

Dates must support approximate, disputed and unknown chronology. Do not imply exact historical dates when evidence is uncertain.

## 14.2 historical_stories

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Story ID |
| destination_id | UUID | FK | Destination |
| historical_period_id | UUID | FK, NULL | Period |
| title | VARCHAR(200) | NOT NULL | Story title |
| introduction | TEXT | NULL | Introduction |
| content_classification | VARCHAR(40) | NOT NULL | Historical classification |
| estimated_date_text | VARCHAR(150) | NULL | Human-readable date |
| publication_status | VARCHAR(30) | NOT NULL | Status |
| created_by | UUID | FK | Creator |
| approved_by | UUID | FK, NULL | Approver |
| created_at | TIMESTAMPTZ | NOT NULL | Creation |
| updated_at | TIMESTAMPTZ | NOT NULL | Update |

Content classifications:

- documented_history
- archaeological_evidence
- architectural_evidence
- religious_narrative
- folklore
- oral_history
- scholarly_interpretation

## 14.3 story_translations

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Translation ID |
| story_id | UUID | FK | Story |
| language_code | VARCHAR(10) | NOT NULL | Language |
| title | VARCHAR(200) | NOT NULL | Translated title |
| introduction | TEXT | NULL | Introduction |
| content | TEXT | NOT NULL | Story content |
| translation_status | VARCHAR(30) | NOT NULL | Review status |

Unique constraint: `(story_id, language_code)`.

## 14.4 historical_timeline_events

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Timeline ID |
| story_id | UUID | FK | Story |
| event_title | VARCHAR(200) | NOT NULL | Event title |
| event_description | TEXT | NULL | Description |
| event_year | INTEGER | NULL | Approximate year |
| date_label | VARCHAR(150) | NULL | Display date |
| chronological_order | INTEGER | NOT NULL | Sequence |
| confidence_level | VARCHAR(30) | NULL | Evidence confidence |

## 14.5 historical_media

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Media ID |
| story_id | UUID | FK | Story |
| media_type | VARCHAR(20) | NOT NULL | Media type |
| storage_key | TEXT | NOT NULL | Object key |
| caption | TEXT | NULL | Caption |
| attribution | TEXT | NULL | Attribution |
| usage_rights | VARCHAR(50) | NOT NULL | Rights classification |

## 14.6 historical_sources

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Source ID |
| story_id | UUID | FK | Story |
| source_title | VARCHAR(300) | NOT NULL | Source title |
| author | VARCHAR(200) | NULL | Author |
| publisher | VARCHAR(200) | NULL | Publisher |
| source_url | TEXT | NULL | URL |
| publication_year | INTEGER | NULL | Publication year |
| page_reference | VARCHAR(100) | NULL | Page or section |
| source_type | VARCHAR(50) | NOT NULL | Source classification |

# 15. PARTNER MANAGEMENT DATABASE

## 15.1 partners

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Partner ID |
| legal_name | VARCHAR(200) | NOT NULL | Legal name |
| business_name | VARCHAR(200) | NOT NULL | Public business name |
| partner_type | VARCHAR(50) | NOT NULL | Business type |
| email | VARCHAR(255) | NULL | Contact email |
| phone_number | VARCHAR(20) | NULL | Contact number |
| website_url | TEXT | NULL | Website |
| address | TEXT | NULL | Business address |
| region_id | UUID | FK | Region |
| verification_status | VARCHAR(30) | NOT NULL | Verification |
| created_at | TIMESTAMPTZ | NOT NULL | Creation |
| updated_at | TIMESTAMPTZ | NOT NULL | Update |

## 15.2 partner_users

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| partner_id | UUID | FK | Partner |
| user_id | UUID | FK | User |
| partner_role | VARCHAR(40) | NOT NULL | Partner permission |
| created_at | TIMESTAMPTZ | NOT NULL | Creation |

Primary key: `(partner_id, user_id)`.

## 15.3 partner_listings

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Listing ID |
| partner_id | UUID | FK | Partner |
| destination_id | UUID | FK, NULL | Related destination |
| title | VARCHAR(200) | NOT NULL | Listing title |
| description | TEXT | NULL | Description |
| location | GEOGRAPHY(Point,4326) | NULL | Location |
| website_url | TEXT | NULL | Booking or website URL |
| listing_status | VARCHAR(30) | NOT NULL | Status |
| approved_at | TIMESTAMPTZ | NULL | Approval time |
| created_at | TIMESTAMPTZ | NOT NULL | Creation |
| updated_at | TIMESTAMPTZ | NOT NULL | Update |

## 15.4 partner_offers

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Offer ID |
| partner_id | UUID | FK | Partner |
| title | VARCHAR(200) | NOT NULL | Offer title |
| description | TEXT | NULL | Description |
| discount_type | VARCHAR(30) | NULL | Offer type |
| discount_value | NUMERIC(10,2) | NULL | Discount value |
| promo_code | VARCHAR(80) | NULL | Promotion code |
| starts_at | TIMESTAMPTZ | NULL | Start |
| ends_at | TIMESTAMPTZ | NULL | Expiry |
| terms | TEXT | NULL | Terms |
| status | VARCHAR(30) | NOT NULL | Offer status |
| approved_at | TIMESTAMPTZ | NULL | Approval |

Offers must have valid terms, dates and approval before publication.

## 15.5 partner_referrals

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Referral ID |
| partner_id | UUID | FK | Partner |
| offer_id | UUID | FK, NULL | Offer |
| user_id | UUID | FK, NULL | User |
| referral_code | VARCHAR(120) | UNIQUE | Tracking identifier |
| clicked_at | TIMESTAMPTZ | NOT NULL | Click time |
| conversion_status | VARCHAR(30) | NOT NULL | Conversion status |
| commission_amount | NUMERIC(12,2) | NULL | Commission |
| currency_code | CHAR(3) | NULL | Currency |
| converted_at | TIMESTAMPTZ | NULL | Conversion time |

Referral records must follow partner agreements and applicable privacy requirements.

# 16. NOTIFICATION DATABASE

## 16.1 notifications

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Notification ID |
| user_id | UUID | FK | User |
| notification_type | VARCHAR(50) | NOT NULL | Type |
| title | VARCHAR(200) | NOT NULL | Title |
| body | TEXT | NOT NULL | Message |
| data | JSONB | NULL | Additional data |
| read_at | TIMESTAMPTZ | NULL | Read timestamp |
| created_at | TIMESTAMPTZ | NOT NULL | Creation |

## 16.2 notification_preferences

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Preference ID |
| user_id | UUID | FK | User |
| notification_type | VARCHAR(50) | NOT NULL | Notification type |
| is_enabled | BOOLEAN | NOT NULL | Enabled status |

Unique constraint: `(user_id, notification_type)`.

# 17. USER CONTRIBUTIONS AND MODERATION

## 17.1 user_submissions

Stores user-generated content and contributions.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Submission ID |
| user_id | UUID | FK | User |
| destination_id | UUID | FK, NULL | Destination |
| submission_type | VARCHAR(40) | NOT NULL | Contribution type |
| content | TEXT | NULL | Text content |
| media_storage_key | TEXT | NULL | Media reference |
| status | VARCHAR(30) | NOT NULL | Review status |
| reviewed_by | UUID | FK, NULL | Reviewer |
| reviewed_at | TIMESTAMPTZ | NULL | Review time |
| created_at | TIMESTAMPTZ | NOT NULL | Creation |

## 17.2 user_reports

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Report ID |
| reporter_user_id | UUID | FK | Reporting user |
| reported_user_id | UUID | FK, NULL | Reported user |
| content_reference_id | UUID | NULL | Related content |
| report_type | VARCHAR(50) | NOT NULL | Report type |
| description | TEXT | NULL | Report details |
| status | VARCHAR(30) | NOT NULL | Report status |
| created_at | TIMESTAMPTZ | NOT NULL | Creation |

## 17.3 moderation_actions

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Action ID |
| report_id | UUID | FK, NULL | Related report |
| submission_id | UUID | FK, NULL | Related submission |
| moderator_id | UUID | FK | Moderator |
| action_type | VARCHAR(50) | NOT NULL | Action |
| reason | TEXT | NULL | Reason |
| created_at | TIMESTAMPTZ | NOT NULL | Action time |

# 18. SYSTEM ADMINISTRATION DATABASE

## 18.1 audit_logs

Stores administrative and sensitive operational activity.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Log ID |
| actor_user_id | UUID | FK, NULL | Actor |
| action | VARCHAR(100) | NOT NULL | Action |
| entity_type | VARCHAR(100) | NOT NULL | Entity type |
| entity_id | UUID | NULL | Entity reference |
| before_data | JSONB | NULL | Previous state |
| after_data | JSONB | NULL | New state |
| request_id | VARCHAR(100) | NULL | Request identifier |
| created_at | TIMESTAMPTZ | NOT NULL | Timestamp |

Do not store passwords, authentication tokens or unnecessary personal information in audit logs.

## 18.2 analytics_events

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Event ID |
| user_id | UUID | FK, NULL | User |
| anonymous_id | VARCHAR(120) | NULL | Anonymous session |
| event_name | VARCHAR(100) | NOT NULL | Event name |
| event_properties | JSONB | NULL | Event metadata |
| session_id | VARCHAR(120) | NULL | Session |
| occurred_at | TIMESTAMPTZ | NOT NULL | Event timestamp |
| received_at | TIMESTAMPTZ | NOT NULL | Server receipt |

Use an appropriate retention and aggregation policy for analytics data.

## 18.3 content_versions

Stores historical versions of managed content.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Version ID |
| entity_type | VARCHAR(100) | NOT NULL | Content type |
| entity_id | UUID | NOT NULL | Content ID |
| version_number | INTEGER | NOT NULL | Version |
| content_snapshot | JSONB | NOT NULL | Stored version |
| changed_by | UUID | FK | Editor |
| change_reason | TEXT | NULL | Reason |
| created_at | TIMESTAMPTZ | NOT NULL | Version time |

Unique constraint: `(entity_type, entity_id, version_number)`.

# 19. IMPORTANT DATABASE RELATIONSHIPS

```text
USERS
 |
 +---- USER_PROFILES
 |
 +---- USER_PREFERENCES
 |
 +---- USER_ROLES
 |
 +---- TRIPS
 |       |
 |       +---- TRIP_DESTINATIONS
 |                   |
 |                   +---- DESTINATIONS
 |
 +---- USER_MISSIONS
 |       |
 |       +---- MISSIONS
 |       |
 |       +---- MISSION_SUBMISSIONS
 |                   |
 |                   +---- MISSION_VERIFICATIONS
 |                   |
 |                   +---- LOCATION_CHECKINS
 |
 +---- XP_TRANSACTIONS
 |
 +---- USER_BADGES
 |
 +---- USER_ACHIEVEMENTS
 |
 +---- PASSPORT_RECORDS
 |
 +---- VISITED_DESTINATIONS
 |
 +---- NOTIFICATIONS

REGIONS
 |
 +---- REGIONS (parent-child hierarchy)
 |
 +---- DESTINATIONS
 |       |
 |       +---- DESTINATION_TRANSLATIONS
 |       +---- DESTINATION_MEDIA
 |       +---- DESTINATION_FACILITIES
 |       +---- DESTINATION_SOURCES
 |       +---- MISSIONS
 |       +---- HISTORICAL_STORIES
 |
 +---- CIRCUITS
 |
 +---- PARTNERS

MISSIONS
 |
 +---- MISSION_TRANSLATIONS
 +---- MISSION_REQUIREMENTS
 +---- USER_MISSIONS

CIRCUITS
 |
 +---- CIRCUIT_TRANSLATIONS
 +---- CIRCUIT_DESTINATIONS
              |
              +---- DESTINATIONS

HISTORICAL_STORIES
 |
 +---- STORY_TRANSLATIONS
 +---- HISTORICAL_TIMELINE_EVENTS
 +---- HISTORICAL_MEDIA
 +---- HISTORICAL_SOURCES

PARTNERS
 |
 +---- PARTNER_USERS
 +---- PARTNER_LISTINGS
 +---- PARTNER_OFFERS
 +---- PARTNER_REFERRALS
```

# 20. INDEXING STRATEGY

Indexes are essential for performance, especially for geographical searches and user progress queries.

## 20.1 Primary Indexes

PostgreSQL automatically creates indexes for primary keys and unique constraints.

## 20.2 Foreign-Key Indexes

Create indexes on frequently queried foreign keys.

Examples:

- destinations.region_id
- destinations.category_id
- missions.destination_id
- trips.user_id
- user_missions.user_id
- user_missions.mission_id
- xp_transactions.user_id
- user_badges.user_id
- historical_stories.destination_id
- partner_listings.partner_id

## 20.3 Geospatial Index

```sql
CREATE INDEX idx_destinations_location
ON destinations
USING GIST (location);
```

## 20.4 Additional Indexes

```sql
CREATE INDEX idx_destinations_region_id
ON destinations(region_id);

CREATE INDEX idx_destinations_category_id
ON destinations(category_id);

CREATE INDEX idx_destinations_publication_status
ON destinations(publication_status);

CREATE INDEX idx_user_missions_user_status
ON user_missions(user_id, status);

CREATE INDEX idx_xp_transactions_user_created
ON xp_transactions(user_id, created_at DESC);

CREATE INDEX idx_historical_stories_destination
ON historical_stories(destination_id);

CREATE INDEX idx_trips_user_id
ON trips(user_id);

CREATE INDEX idx_notifications_user_created
ON notifications(user_id, created_at DESC);

CREATE INDEX idx_analytics_events_name_time
ON analytics_events(event_name, occurred_at DESC);
```

Index creation should be refined after examining real query patterns using `EXPLAIN ANALYZE`.

Avoid unnecessary indexes because they increase storage and write overhead.

# 21. DATABASE CONSTRAINTS

The following constraints are essential.

## 21.1 User Constraints

- Valid account status.
- Unique authentication identifiers.
- Valid language codes.
- Valid username format.

## 21.2 Destination Constraints

- Valid region reference.
- Valid category reference.
- Non-null location for published destinations.
- Positive geofence radius when provided.
- Valid publication status.

## 21.3 Mission Constraints

- XP cannot be negative.
- Completion limits must be positive.
- End time cannot precede start time.
- Difficulty must be from the approved list.
- Verification method must be valid.

## 21.4 Progression Constraints

- Level thresholds must increase.
- XP transactions must have valid transaction types.
- Duplicate mission rewards must be prevented.
- User badges must not be duplicated unless repeatability is intended.

## 21.5 Trip Constraints

- End date cannot precede start date.
- Destination sequence must be unique within a trip.

## 21.6 Partner Constraints

- Partner listings require approved partners before publication.
- Offers must have valid date ranges.
- Commission and currency values must be validated.

# 22. DATABASE SECURITY

## 22.1 Access Control

Use separate database roles.

Recommended roles:

- sanchara_owner
- sanchara_migrator
- sanchara_app
- sanchara_readonly
- sanchara_analytics

The application role must not have unrestricted database-owner privileges.

## 22.2 Sensitive Data

Protect:

- Password hashes.
- Contact information.
- Authentication identifiers.
- Location records.
- User reports.
- Private submissions.
- Administrative logs.

## 22.3 Row-Level Security

Consider PostgreSQL Row-Level Security for particularly sensitive user-owned records.

The application must still enforce authorisation at the API level.

## 22.4 Backups

Implement:

- Automated database backups.
- Point-in-time recovery where supported.
- Encrypted backup storage.
- Controlled backup access.
- Periodic restoration tests.

Backup retention must follow the approved operational and legal retention policy.

# 23. DATABASE MIGRATION STRATEGY

Use a migration tool compatible with the selected backend framework.

Recommended options:

- TypeORM migrations.
- Prisma Migrate.
- Drizzle migrations.

Select one migration system and use it consistently.

Migration rules:

1. Every schema change must have a migration.
2. Migrations must be version-controlled.
3. Production migrations must be reviewed.
4. Destructive changes require a backup and rollback plan.
5. Database changes must be tested in staging.
6. Seed data must be separated from schema migrations.

Never manually modify production database structures without recording the change in the migration history.

# 24. INITIAL SEED DATA

The following records are proposed initial categories and system configurations.

## 24.1 Initial Region Records

```text
India
  |
  +---- Maharashtra
           |
           +---- Kolhapur District
                    |
                    +---- Kolhapur City
                    +---- Panhala
                    +---- Other approved towns and villages
```

These are seed-data examples. The complete region list must be validated against authoritative administrative boundaries.

## 24.2 Initial Destination Categories

1. Historical Places
2. Forts
3. Temples
4. Religious Sites
5. Natural Attractions
6. Lakes and Waterfalls
7. Wildlife and Biodiversity
8. Museums
9. Architecture
10. Cultural Experiences
11. Local Markets
12. Food Experiences
13. Adventure Activities
14. Heritage Villages

## 24.3 Initial Mission Types

- Exploration
- Location Check-in
- Quiz
- Photo Challenge
- Historical Discovery
- Cultural Experience
- Nature Observation
- Circuit Challenge
- Special Event

## 24.4 Initial Languages

- Marathi
- English
- Hindi

## 24.5 Initial Level Configuration

| Level | XP Threshold |
|---|---:|
| 1 | 0 |
| 2 | 100 |
| 3 | 300 |
| 4 | 600 |
| 5 | 1,000 |

These are illustrative game-balancing values, not final commercial reward commitments.

# 25. IMPORTANT IMPLEMENTATION DECISIONS

Before implementation, the development team must resolve the following:

1. Whether authentication will be built directly or delegated to an identity provider.
2. Whether guest accounts can save progress.
3. Whether usernames are mandatory.
4. Whether users can have multiple roles.
5. Whether missions can be repeated.
6. Whether XP can be reversed.
7. Whether badges can be earned more than once.
8. Whether verified visits are distinct from completed missions.
9. How location data will be retained.
10. Which map provider will be used.
11. Whether partners can manage their own listings.
12. Which content requires expert review.
13. Whether premium subscriptions are included in the MVP.
14. Whether payment and booking integrations are deferred.
15. Whether user-generated content is included in the first release.

These decisions must be documented before the production schema is frozen.

# 26. RECOMMENDED MVP DATABASE SCOPE

Do not implement every table at once.

The first development release should prioritise:

## Essential Tables

**User Management**
- users
- user_profiles
- user_preferences
- roles
- user_roles

**Tourism**
- regions
- destination_categories
- destinations
- destination_translations
- destination_media
- destination_sources

**Gameplay**
- missions
- mission_translations
- mission_requirements
- user_missions
- mission_submissions
- mission_verifications
- location_checkins

**Progression**
- levels
- xp_transactions
- badges
- user_badges

**Passport**
- passport_records
- visited_destinations

**Administration**
- audit_logs

## Phase 2 Tables

- circuits
- circuit_destinations
- trips
- trip_destinations
- historical_periods
- historical_stories
- story_translations
- historical_timeline_events
- historical_sources
- notifications
- notification_preferences

## Phase 3 Tables

- partners
- partner_users
- partner_listings
- partner_offers
- partner_referrals
- achievements
- user_achievements
- user_submissions
- user_reports
- moderation_actions
- analytics_events
- content_versions

This phased approach reduces unnecessary initial development work.

# 27. DATABASE ACCEPTANCE CRITERIA

The database is ready for initial backend integration when:

1. PostgreSQL is configured.
2. PostGIS is enabled.
3. UUID generation works.
4. Core tables are created.
5. Primary keys are defined.
6. Foreign-key relationships are valid.
7. Unique constraints are tested.
8. Required indexes are created.
9. Destination coordinates can be stored.
10. Nearby destination queries work.
11. Mission records can be created.
12. User mission progress can be recorded.
13. Duplicate XP transactions are prevented.
14. Passport records can be updated consistently.
15. Translation records can be retrieved.
16. Admin permissions can be enforced.
17. Database migrations run successfully.
18. Backup and restoration are tested.

# 28. FINAL DATABASE ARCHITECTURE SUMMARY

SANCHARA will use PostgreSQL with PostGIS as its primary database.

The schema is organised around twelve domains:

1. User Management
2. Tourism Management
3. Discovery Circuits
4. Trip Management
5. Game Management
6. Game Progression
7. Adventure Passport
8. Time Traveller
9. Partner Management
10. Notifications
11. User Contributions and Moderation
12. System Administration

The database will support:

- Multiple regions and destinations.
- Geographical destination searches.
- Location-based missions.
- Verified mission completion.
- XP and level progression.
- Digital achievements.
- Adventure Passport records.
- Historical storytelling.
- Multilingual content.
- Trip planning.
- Tourism partnerships.
- Administrative workflows.

The initial implementation will focus on the essential Kolhapur pilot database, with additional modules introduced as SANCHARA expands.

**END OF DATABASE_SCHEMA.md**
