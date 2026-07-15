# Dataverse Schema - Events App

## 1. Overview
This document defines the Dataverse schema for the Events App described in [events-app-instructions.md](events-app-instructions.md).

It is aligned to the environment and solution metadata in [power-platform.md](power-platform.md):
- Solution: Events App (`EventsApp`)
- Prefix: `events`

This schema is designed for the MVP first, with optional later-phase entities clearly separated.

## 2. Key Assumptions
- Authentication is Microsoft 365 / Entra ID.
- No custom user table is required.
- User identity should use Dataverse `systemuser` lookups for internal ownership and operational access control.
- Attendee identity should be captured in registration records (for example email/UPN), not in a dedicated app user entity.
- Sensitive attendee requirement data (dietary/accessibility/religious) must be protected with field-level security and retention controls.

## 3. Naming and Standards
- All custom tables and columns use the `events_` publisher prefix.
- Use singular table display names and singular logical names.
- Use Dataverse choices (global choice sets where reusable) for statuses and controlled vocabularies.
- Use alternate keys to prevent duplicate registrations/bookings.
- Use ownership and security roles to enforce least privilege.

## 4. MVP Table Model

### 4.1 `events_event` (Event)
Purpose: Root entity for each event lifecycle.

Core columns:
- `events_name` (Text, required)
- `events_eventnumber` (Text, optional, business reference)
- `events_theme` (Text)
- `events_sponsor` (Text)
- `events_budgetorcostcentre` (Text)
- `events_audiencecategory` (Choice)
- `events_startdatetime` (DateTime, required)
- `events_enddatetime` (DateTime, required)
- `events_maxcapacity` (Whole Number)
- `events_status` (Choice, required)
- `events_owneruser` (Lookup -> `systemuser`, required)
- `events_organiserteam` (Lookup -> `team`, optional)
- `events_venueid` (Lookup -> `events_venue`, optional)
- `events_posteventcontenturl` (URL)
- `events_retentionpolicyapplied` (Choice)
- `events_retentionapplieddate` (DateTime)

Suggested calculated/rollup columns:
- `events_currentregistrations` (rollup from registrations)
- `events_currentsessionbookings` (rollup from bookings)

### 4.2 `events_session` (Session)
Purpose: Agenda items and breakout sessions.

Core columns:
- `events_name` (Text, required)
- `events_eventid` (Lookup -> `events_event`, required)
- `events_description` (Multiline Text)
- `events_startdatetime` (DateTime, required)
- `events_enddatetime` (DateTime, required)
- `events_location` (Text)
- `events_requiresbooking` (Yes/No)
- `events_capacity` (Whole Number)
- `events_sessiontype` (Choice)
- `events_deliverymethod` (Choice)
- `events_joiningurl` (URL)
- `events_notes` (Multiline Text)

Suggested rollup:
- `events_currentbookings` (rollup count from `events_booking`)

### 4.3 `events_registration` (Registration)
Purpose: Attendee registration, RSVP, and requirement capture.

Core identity columns:
- `events_name` (Text, required; derived display)
- `events_eventid` (Lookup -> `events_event`, required)
- `events_attendeeemail` (Email, required)
- `events_attendeedisplayname` (Text, required)
- `events_attendeeupn` (Text, optional)
- `events_attendeeobjectid` (Text, optional)

Lifecycle columns:
- `events_rsvpstatus` (Choice, required)
- `events_registrationstatus` (Choice, required)
- `events_registrationdate` (DateTime, required)
- `events_confirmationsentdate` (DateTime)
- `events_remindersentdate` (DateTime)

Sensitive requirement columns (field-level security required):
- `events_dietaryrequirements` (Multi-select Choice)
- `events_dietarynotes` (Text)
- `events_accessibilityneeds` (Multi-select Choice)
- `events_accessibilitynotes` (Text)
- `events_religiousorculturalneeds` (Multi-select Choice)
- `events_religiousnotes` (Text)

Consent columns:
- `events_consenttorecording` (Yes/No)
- `events_consenttophotography` (Yes/No)
- `events_consenttoemailfollowup` (Yes/No)
- `events_consentdate` (DateTime)

Retention/audit columns:
- `events_sensitivedataanonymised` (Yes/No)
- `events_sensitivedataanonymiseddate` (DateTime)

### 4.4 `events_booking` (Session Booking)
Purpose: Attendee booking for optional/required sessions.

Core columns:
- `events_name` (Text, required)
- `events_eventid` (Lookup -> `events_event`, required)
- `events_sessionid` (Lookup -> `events_session`, required)
- `events_registrationid` (Lookup -> `events_registration`, required)
- `events_bookingstatus` (Choice, required)
- `events_bookingdate` (DateTime, required)
- `events_cancellationdate` (DateTime)
- `events_cancellationreason` (Text)
- `events_notes` (Multiline Text)

### 4.5 `events_speaker` (Speaker)
Purpose: Reusable internal/external speaker profile.

Core columns:
- `events_name` (Text, required)
- `events_biography` (Multiline Text)
- `events_title` (Text)
- `events_department` (Text)
- `events_isinternalspeaker` (Yes/No)
- `events_email` (Email)
- `events_phone` (Text)
- `events_companyaffiliation` (Text)
- `events_photourl` (URL)
- `events_preferredcontactmethod` (Choice)
- `events_isactive` (Yes/No)

### 4.6 `events_sessionspeaker` (Session-Speaker Assignment)
Purpose: Many-to-many bridge between sessions and speakers.

Core columns:
- `events_name` (Text, required)
- `events_sessionid` (Lookup -> `events_session`, required)
- `events_speakerid` (Lookup -> `events_speaker`, required)
- `events_presentationorder` (Whole Number)
- `events_isprimarypresenter` (Yes/No)
- `events_notesforspeaker` (Multiline Text)

### 4.7 `events_venue` (Venue)
Purpose: Reusable venue master data.

Core columns:
- `events_name` (Text, required)
- `events_venuecode` (Text, optional business key)
- `events_address` (Text)
- `events_city` (Text)
- `events_postalcode` (Text)
- `events_country` (Text)
- `events_totalcapacity` (Whole Number)
- `events_numberofrooms` (Whole Number)
- `events_parkingavailable` (Yes/No)
- `events_parkingnotes` (Text)
- `events_publictransitaccess` (Text)
- `events_accessibilityfeatures` (Multi-select Choice)
- `events_wifiavailable` (Yes/No)
- `events_avcapabilities` (Text)
- `events_contactperson` (Text)
- `events_contactemail` (Email)
- `events_contactphone` (Text)
- `events_mapurl` (URL)
- `events_isactive` (Yes/No)

### 4.8 `events_supplier` (Supplier Assignment)
Purpose: Event-specific supplier/support assignment (AV, catering, facilities, etc).

Core columns:
- `events_name` (Text, required)
- `events_eventid` (Lookup -> `events_event`, required)
- `events_suppliertype` (Choice, required)
- `events_contactperson` (Text, required)
- `events_contactemail` (Email, required)
- `events_contactphone` (Text, required)
- `events_companyname` (Text)
- `events_responsibilities` (Multiline Text)
- `events_requireddeliverables` (Multiline Text)
- `events_readinessstatus` (Choice)
- `events_readinessdate` (DateTime)
- `events_isconfirmed` (Yes/No)
- `events_confirmationdate` (DateTime)
- `events_status` (Choice)
- `events_notes` (Multiline Text)

### 4.9 `events_communicationlog` (Communication Log)
Purpose: Audit trail of invitations, reminders, confirmations, follow-ups.

Core columns:
- `events_name` (Text, required)
- `events_eventid` (Lookup -> `events_event`, required)
- `events_registrationid` (Lookup -> `events_registration`, optional)
- `events_communicationtype` (Choice, required)
- `events_channelused` (Choice, required)
- `events_sentdatetime` (DateTime, required)
- `events_sentby` (Lookup -> `systemuser`, optional)
- `events_subject` (Text)
- `events_contentsummary` (Multiline Text)
- `events_recipientlistsnapshot` (Multiline Text)
- `events_deliverystatus` (Choice)
- `events_failurereason` (Text)
- `events_automationtriggered` (Yes/No)
- `events_flowreference` (Text)

### 4.10 `events_feedback` (Feedback)
Purpose: Event-level and session-level feedback capture.

Core columns:
- `events_name` (Text, required)
- `events_eventid` (Lookup -> `events_event`, required)
- `events_sessionid` (Lookup -> `events_session`, optional)
- `events_registrationid` (Lookup -> `events_registration`, required)
- `events_feedbacktype` (Choice, required)
- `events_submissiondatetime` (DateTime, required)
- `events_overallrating` (Choice)
- `events_contentrating` (Choice)
- `events_organisationrating` (Choice)
- `events_venuerating` (Choice)
- `events_recommendationscore` (Whole Number)
- `events_areasforimprovement` (Multi-select Choice)
- `events_commentsfreetext` (Multiline Text)
- `events_isanonymous` (Yes/No)

### 4.11 `events_configuration` (Configuration)
Purpose: Application configuration, lookup values, templates, and policy parameters.

Core columns:
- `events_name` (Text, required)
- `events_configtype` (Choice, required)
- `events_key` (Text, required)
- `events_value` (Text)
- `events_valueasnumber` (Whole Number)
- `events_valueasdatetime` (DateTime)
- `events_description` (Multiline Text)
- `events_sortorder` (Whole Number)
- `events_isactive` (Yes/No)
- `events_effectivefrom` (DateTime)
- `events_effectiveto` (DateTime)

## 5. Optional Later-Phase Tables (Non-MVP)

### 5.1 `events_checkin` (Check-in)
Purpose: Event-day attendance capture.

Core columns:
- `events_name` (Text, required)
- `events_eventid` (Lookup -> `events_event`, required)
- `events_registrationid` (Lookup -> `events_registration`, required)
- `events_checkinmethod` (Choice, required)
- `events_checkindatetime` (DateTime, required)
- `events_checkinlocation` (Text)
- `events_checkedinby` (Lookup -> `systemuser`, optional)
- `events_notes` (Text)

### 5.2 `events_attendeeeventdaylog` (Event-Day Activity)
Purpose: Optional in-event participation telemetry (Q&A, polling, room joins).

Core columns:
- `events_name` (Text, required)
- `events_eventid` (Lookup -> `events_event`, required)
- `events_registrationid` (Lookup -> `events_registration`, required)
- `events_sessionid` (Lookup -> `events_session`, optional)
- `events_logtype` (Choice, required)
- `events_eventdatetime` (DateTime, required)
- `events_eventdetails` (Multiline Text)
- `events_location` (Text)

## 6. Relationships and Cardinality
- Event 1:N Session
- Event 1:N Registration
- Event 1:N Supplier
- Event 1:N Communication Log
- Event 1:N Feedback
- Event N:1 Venue
- Session 1:N Booking
- Registration 1:N Booking
- Session M:N Speaker via `events_sessionspeaker`
- Registration 1:N Feedback
- Optional: Event 1:N Check-in; Registration 1:N Check-in

## 7. Recommended Global Choice Sets
- Event Status: Draft, Planning, Ready, Published, InProgress, Completed, Closed, Archived
- RSVP Status: Invited, Accepted, Declined, Tentative, NoResponse, Withdrawn
- Registration Status: Pending, Registered, Confirmed, CheckedIn, Attended, Cancelled, NoShow
- Booking Status: PendingApproval, Booked, Cancelled, Attended, NoShow
- Session Type: Keynote, Breakout, Workshop, QA, Networking, Lunch, Other
- Delivery Method: InPerson, Hybrid, Virtual
- Communication Type: Invitation, Confirmation, Reminder, FollowUp, FeedbackRequest, Cancellation, Other
- Communication Channel: Email, TeamsMessage, OutlookInvite, InApp, SMSFuture
- Supplier Type: Catering, AVTech, Facilities, Security, Cleaning, Signage, Transport, Other
- Supplier Readiness Status: Planning, Confirmed, Briefed, Delivered, IssueReported, Resolved
- Audience Category: AllStaff, LeadershipOnly, DepartmentSpecific, InviteOnly, ExternalRestricted
- Dietary Requirements (multi-select): Vegetarian, Vegan, Halal, Kosher, GlutenFree, NutAllergy, DairyFree, Other
- Accessibility Needs (multi-select): WheelchairAccess, AccessibleRestroom, HearingSupport, VisualSupport, MobilityAidSupport, QuietRoom, PrayerSpace, Other
- Religious/Cultural Needs (multi-select): PrayerSpace, ReflectionSpace, FastingAwareness, ObservanceTiming, Other
- Feedback Area (multi-select): Content, Speakers, LogisticsTiming, VenueFacilities, Catering, AVTechnology, Accessibility, Networking, Other
- Retention Policy Applied: None, Anonymised, PartiallyDeleted, FullyDeleted, Retained
- Check-in Method (optional): QRScan, BadgeSwipe, ManualEntry, Kiosk, Mobile

## 8. Alternate Keys and Uniqueness
Recommended alternate keys:
- `events_event`: `events_eventnumber` (when populated)
- `events_registration`: (`events_eventid`, `events_attendeeemail`)
- `events_booking`: (`events_sessionid`, `events_registrationid`)
- `events_sessionspeaker`: (`events_sessionid`, `events_speakerid`)
- `events_configuration`: (`events_configtype`, `events_key`)
- `events_venue`: `events_venuecode` (if used)

## 9. Index Recommendations
Add indexes on commonly filtered/sorted fields:
- `events_event`: `events_startdatetime`, `events_status`, `events_owneruser`
- `events_session`: `events_eventid`, `events_startdatetime`
- `events_registration`: `events_eventid`, `events_rsvpstatus`, `events_registrationstatus`, `events_attendeeemail`
- `events_booking`: `events_sessionid`, `events_registrationid`, `events_bookingstatus`
- `events_supplier`: `events_eventid`, `events_suppliertype`, `events_readinessstatus`
- `events_feedback`: `events_eventid`, `events_submissiondatetime`
- `events_communicationlog`: `events_eventid`, `events_communicationtype`, `events_sentdatetime`

## 10. Security Model

### 10.1 Roles
Recommended custom roles:
- Event Organiser
- Attendee
- Speaker
- Operational Support
- App Support Admin
- Analytics (optional/later phase)

### 10.2 Access Principles
- Event Organisers: full create/update for events they own/are assigned.
- Attendees: self-service access to own registrations/bookings/feedback only.
- Speakers: access to assigned sessions and own speaker details.
- Operational Support: restricted read access to logistics/supplier and approved requirement summaries.
- Support Admin: audit/support access, not broad default access to sensitive free text.

### 10.3 Field-Level Security (Mandatory)
Apply field-level security profiles to these `events_registration` columns:
- `events_dietaryrequirements`
- `events_dietarynotes`
- `events_accessibilityneeds`
- `events_accessibilitynotes`
- `events_religiousorculturalneeds`
- `events_religiousnotes`
- `events_attendeeupn`
- `events_attendeeobjectid`

## 11. Retention and Anonymization

Recommended baseline policy (confirm with governance/privacy teams):
- Keep event/session structural records for operational history and reporting.
- Remove or anonymize sensitive requirement free-text shortly after event close.
- Keep only de-identified aggregates where possible for planning trends.
- Set and track anonymization action using:
  - `events_sensitivedataanonymised`
  - `events_sensitivedataanonymiseddate`
- Use scheduled Power Automate flow to apply retention/anonymization rules by event status/date.

Suggested anonymization actions:
- Null sensitive note fields.
- Remove direct identifiers from retained analytic copies where required.
- Keep consent audit fields only as long as policy requires.

## 12. Requirement Coverage Mapping (MVP)
- Event setup and lifecycle: `events_event`
- Agenda/session planning: `events_session`, `events_sessionspeaker`, `events_speaker`
- Venue/logistics: `events_venue`, `events_supplier`
- Registration and attendee requirements: `events_registration`, `events_booking`
- Communications: `events_communicationlog`
- Post-event feedback and content linkage: `events_feedback`, `events_event.events_posteventcontenturl`
- Configuration and template values: `events_configuration`

## 13. Out of Scope for MVP
- QR/code check-in implementation details (table included as optional only)
- Real-time event-day telemetry and dashboards (optional tables only)
- External supplier direct portal access (can be introduced later with additional security design)

## 14. Implementation Notes for Solution Packaging
- Add all custom tables/columns to the `EventsApp` solution.
- Ensure all artifacts preserve the `events` publisher prefix.
- Create global choice sets first, then table columns, then relationships, then forms/views.
- Configure security roles and field security profiles before UAT.
- Validate duplicate-prevention alternate keys and relationship behaviors during testing.
