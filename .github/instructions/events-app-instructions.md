# Event Organisation App - High-Level Design

## Purpose

The Event Organisation App is an internal Microsoft Power Platform solution for planning and managing internal events. It replaces fragmented event coordination across email, Outlook invitations, spreadsheets, presentation packs, informal checklists and manual chasing with a single governed workflow.

The design is intended for a coding agent or delivery team to understand the target solution, MVP scope, data model, security expectations and implementation approach.

## Source Document Metadata

| Field | Value |
| --- | --- |
| Source title | Group IT High-Level Design - Event organisation app |
| Version | 0.1 |
| Version date | 20/05/2026 |
| Business unit | Group - One Tech |
| Prepared by | Paul Kennedy, Sam Cole and Ricky Tanner |
| Revision description | Initial draft from Copilot summary of design thinking session |

## Scope Clarification

The original document mixed mandatory MVP items with desirable later-phase features. This cleaned version uses the following scope split:

| Scope | Included capabilities |
| --- | --- |
| MVP | Event setup, agenda planning, speaker and supplier coordination, venue and logistics tracking, attendee registration, dietary and accessibility requirement capture, attendee communications, reminders, planning checklists, post-event content links and feedback collection. |
| Later phase / optional | QR or code-based check-in, live agenda updates, wayfinding, in-event notifications, audience participation links, real-time operational dashboards and richer attendee event-day engagement. |

## Current State

There is no single strategic platform for internal event management. Existing processes are manual and fragmented across email, Outlook, spreadsheets, presentation packs, informal checklists and ad hoc coordination between organisers, speakers, facilities, catering, AV and attendees.

Current pain points include:

- Event information held in multiple places.
- Inconsistent communications to attendees and stakeholders.
- Manual tracking of actions and readiness.
- Inconsistent capture of attendee requirements such as dietary needs, accessibility needs, travel details, breakout preferences and feedback.
- Limited supplier coordination tracking.
- Limited visibility from invitation through post-event follow-up.

## Target Architecture

The target architecture is a SharePoint-first Power Platform solution using standard Microsoft 365 capabilities.

| Component | Purpose |
| --- | --- |
| Power Apps canvas app | Primary user interface for organisers and attendees. |
| SharePoint Online lists | Structured data store for events, sessions, registrations, requirements and configuration. |
| SharePoint Online libraries | Storage for event collateral, floorplans, packs, slides and post-event materials. |
| Power Automate | Notifications, reminders, registration workflows and follow-up communications. |
| Outlook | Invitations, reminders, confirmations and follow-up emails. |
| Teams | Optional organiser collaboration or attendee communications where useful. |
| Entra ID | Authentication, single sign-on and group-based access control. |

The MVP should avoid premium connectors and unnecessary custom components unless they are explicitly approved during detailed design.

## Goals and Objectives

The solution should:

- Provide a single source of truth for event details.
- Reduce administrative overhead for organisers.
- Improve attendee experience before the event.
- Improve capture and handling of attendee requirements.
- Support agenda, session, speaker and supplier planning.
- Enable timely invitations, reminders, confirmations and follow-up communications.
- Reduce reliance on disconnected tools.
- Align with security, privacy, access control, governance and support expectations.
- Remain pragmatic and achievable using standard Microsoft 365 services.

## Users and Roles

| Role | Description | Expected access |
| --- | --- | --- |
| Event owner | Accountable person for the event. | Full access to events they own and associated reporting. |
| Organiser | Plans and manages event setup, logistics, registrations and communications. | Create and edit event records, sessions, logistics, communications and attendee summaries. |
| Committee member | Supports event planning and readiness. | Read or limited edit access depending on assigned responsibilities. |
| Speaker | Provides session details and content. | Limited access to assigned session details or content submission process. |
| Operational support | Facilities, AV, catering, security or similar internal support teams. | Access to relevant logistics, supplier and requirement summaries only. |
| Attendee | Registers for events and consumes event information. | Access to their own registration, agenda, joining information and feedback forms. |
| Support role | Supports the application and underlying platform. | Access required for support, controlled by IT service model and least privilege. |

External suppliers are stakeholders in the process, but direct external access is not assumed for the MVP.

## Identity and Access Management

Authentication and authorisation should align with Entra ID and Microsoft 365 controls.

Requirements:

- Use Microsoft 365 single sign-on.
- Use role-based access to separate organiser and attendee functions.
- Manage access through Entra ID security groups where appropriate.
- Apply existing joiner, mover and leaver processes.
- Continue to enforce multifactor authentication, conditional access and device compliance in line with organisational policy.
- Restrict underlying SharePoint data access to the minimum required users and support roles.
- Avoid granting broad direct list access to attendees where item-level or app-mediated access is more appropriate.

## Business Process Overview

The event lifecycle has three stages:

1. Before event: create event, plan agenda, coordinate speakers and suppliers, manage logistics, collect registrations and requirements, send communications.
2. During event: optional later-phase check-in, wayfinding, live updates and operational monitoring.
3. After event: share content, collect feedback, analyse results, archive or retain data according to policy.

The MVP should prioritise the before-event workflow and lightweight after-event follow-up.

## MVP Functional Requirements

### Event Management

- Create and manage event records.
- Capture event name, sponsor, budget or cost centre, theme, audience and preferred dates.
- Track event status from draft through closed or archived.
- Maintain planning checklists and readiness actions.

### Agenda and Session Planning

- Define agenda items and optional breakout sessions.
- Capture session title, description, start and end time, location, capacity and booking requirement.
- Link speakers to sessions.
- Link rooms or capacities to sessions.

### Speaker and Supplier Coordination

- Capture speaker details, biographies and permitted contact details.
- Capture supplier details for AV, catering, facilities, security or similar support areas.
- Track supplier responsibilities, notes and readiness actions.

### Venue and Logistics

- Record venue information, capacity, facilities, parking, travel information and quiet room availability.
- Capture catering requirements and timings.
- Capture AV requirements such as live stream, recording and equipment.
- Capture facilities requirements such as room layout, signage, quiet rooms, health and safety, fire or risk assessment needs.
- Capture accessibility and religious considerations needed for event planning.

### Registration and Attendee Requirements

- Invite attendees and collect RSVPs.
- Create registration records for attendees.
- Capture dietary requirements.
- Capture accessibility needs.
- Capture optional breakout session selections where applicable.
- Capture consent flags where required.
- Allow removal or retention control of personal requirement data after the event.

### Communications

- Send invitations through Outlook.
- Send confirmation emails with event details, registration status and joining information.
- Send reminder communications.
- Send follow-up communications after the event.
- Include registration links, agenda information and joining information in communications.

### Post-Event Follow-Up

- Publish links to event content such as presentations, recordings or packs.
- Collect event-level feedback.
- Collect session-level ratings where sessions exist.
- Analyse attendance versus registrations and feedback trends.
- Close event records and apply retention or archival rules.

## Later-Phase or Optional Requirements

The following capabilities are valuable but should not block the MVP unless approved as low-complexity additions:

- QR or code-based attendee check-in.
- Attendance status updates during the event.
- Live agenda changes.
- Wayfinding or venue navigation.
- Real-time session directions.
- Push notifications for timing or room changes.
- Audience participation links such as Q&A or polling tools.
- In-event operational monitoring for attendance, session capacity and logistics issues.

## Non-Functional Requirements

| Requirement | Expected approach |
| --- | --- |
| Usability | Provide simple organiser and attendee experiences with clear forms, dashboards and status indicators. |
| Accessibility | Align with Microsoft 365 and organisational accessibility standards. |
| Mobile access | Support mobile-friendly access where practical, especially for attendee registration and event information. |
| Performance | Design SharePoint lists with indexing and filtered views to support expected internal event volumes. |
| Maintainability | Use standard Power Platform, SharePoint and Microsoft 365 components. |
| Auditability | Preserve audit trails for important changes where supported by the platform. |
| Supportability | Fit within existing IT service models and Power Platform support patterns. |
| Licensing | Minimise premium connector and premium licensing dependency. |
| Governance | Operate within standard Power Platform, SharePoint and Microsoft 365 governance controls. |

## Data Architecture

Data should be stored in SharePoint lists and libraries. The model should be simple, well-indexed and avoid unnecessary duplication.

### Recommended SharePoint Lists

| List | Purpose | Key fields |
| --- | --- | --- |
| Events | Event header record | EventId, Title, Theme, Sponsor, BudgetOrCostCentre, Audience, StartDateTime, EndDateTime, VenueId, Status, MaxCapacity, OwnerUPN |
| Sessions | Agenda items and breakout sessions | SessionId, EventId, Title, Description, StartDateTime, EndDateTime, Location, Capacity, SpeakerIds, RequiresBooking |
| Registrations | Attendee registration records | RegistrationId, EventId, UserUPN, DisplayName, RSVPStatus, DietaryNeeds, AccessibilityNeeds, ConsentFlags, Status |
| Bookings | Session bookings | BookingId, EventId, SessionId, UserUPN, Status |
| Speakers | Speaker directory | SpeakerId, Name, Bio, InternalOrExternal, ContactDetails, Notes |
| Venues | Venue metadata | VenueId, Name, Address, TravelInfo, Facilities, QuietRoomsAvailable, ParkingInfo, Capacity |
| Suppliers | Supplier contacts and responsibilities | SupplierId, EventId, Type, Contact, Responsibilities, Notes, Status |
| CheckIns | Optional later-phase attendance log | CheckInId, EventId, UserUPN, Timestamp, Method |
| Feedback | Post-event and session feedback | FeedbackId, EventId, SessionId, UserUPN, Rating, Comments, SubmittedOn |
| Config | Lookup and template values | ConfigType, Key, Value, SortOrder, ActiveFlag |

### Recommended SharePoint Libraries

| Library | Purpose |
| --- | --- |
| Event collateral | Presentations, event packs, floorplans and planning documents linked to event records. |
| Post-event content | Slides, recording links and shared materials distributed after events. |

### Data Handling Principles

- Treat general event planning information as internal business data.
- Treat dietary, accessibility, religious or other attendee-specific requirement data as sensitive personal data.
- Minimise free-text personal data capture where structured options are sufficient.
- Apply least-privilege permissions to sensitive requirement data.
- Confirm retention and archival requirements during detailed design.
- Remove or anonymise personal requirement data after the event where required.
- Align data residency with the organisation's Microsoft 365 tenant and SharePoint Online storage locations.
- Align with UK GDPR and internal data handling policies.

## Security and Privacy Requirements

The solution may store personally identifiable information and special category-adjacent details such as dietary, accessibility or religious requirements. These must be minimised, access-controlled and retained only where operationally necessary.

Security and privacy requirements:

- Complete a formal security review before production deployment.
- Complete a privacy assessment before production deployment.
- Use least-privilege access for SharePoint lists and libraries.
- Restrict sensitive attendee requirement data to authorised organiser or operational roles.
- Avoid anonymous public registration for the MVP.
- Use approved Microsoft 365 channels for communications.
- Limit distributed information to intended organisers, attendees and authorised stakeholders.
- Align with internal security policies, identity controls, data handling standards, UK GDPR, Power Platform governance and approved connector usage.
- Append or reference Security Opinion Report, SOC considerations and additional control requirements when available.

Key risks to mitigate:

- Inappropriate access to sensitive attendee requirement data.
- Over-collection of personal information.
- Inconsistent retention of event records.
- Manual workarounds if the solution is not easy to use.
- Poor SharePoint list design as event history grows.

## Application Workflows

### Organiser Workflow

1. Create event
   - Open the app and select create event.
   - Enter event name, sponsor, budget or cost centre, theme, audience and preferred dates.
   - Save the event record.

2. Define event structure
   - Add venue details.
   - Add sessions or breakout sessions.
   - Build agenda time slots and descriptions.
   - Link speakers to sessions.
   - Link capacities or rooms to sessions.

3. Configure logistics
   - Capture catering requirements and timings.
   - Capture AV requirements.
   - Capture facilities requirements.
   - Capture health and safety, fire or risk assessment actions.
   - Capture accessibility and religious considerations.
   - Assign suppliers or support teams.

4. Prepare attendee experience
   - Publish agenda and optional session choices.
   - Configure registration form fields.
   - Configure dietary and accessibility requirement capture.
   - Configure joining information, directions, public transport, parking and venue map links.

5. Publish event
   - Send invitations through Outlook.
   - Include agenda and registration link.
   - Track responses and create registration records.

6. Monitor and manage
   - View registrations versus capacity.
   - View session bookings.
   - View authorised summaries of dietary and accessibility requirements.
   - Send reminders.
   - Adjust sessions or capacity.
   - Update agenda information.

7. Close and follow up
   - Upload presentations, recordings or links.
   - Send thank-you and follow-up messages.
   - Trigger feedback collection.
   - Review attendance, bookings and feedback trends.
   - Close the event and apply retention or archival rules.

### Attendee Workflow

1. Receive invitation
   - Receive email or Teams communication with event overview, agenda preview and registration link.

2. Register for event
   - Open the app or registration form.
   - Confirm attendance.
   - Provide dietary requirements and accessibility needs if applicable.
   - Select breakout sessions if configured.

3. Receive confirmation
   - Receive event details, date, time, location and joining instructions.
   - Receive QR or check-in code only if later-phase check-in is implemented.

4. Prepare for event
   - View full agenda.
   - View session selections.
   - View travel, parking and venue information.

5. After event
   - Access links to presentations, recordings or shared materials.
   - Submit event-level or session-level feedback.

## Power Automate Flow Candidates

| Flow | Trigger | Outcome |
| --- | --- | --- |
| Event created | New Events list item | Initialise default checklist, default status and folder/library structure. |
| Invitation send | Organiser action or event publish status | Send Outlook invitations with registration link and agenda summary. |
| Registration submitted | New or updated Registrations item | Send confirmation email and update capacity tracking. |
| Reminder send | Scheduled or organiser action | Send reminder to registered attendees or non-responders. |
| Requirement summary update | Registration changes | Update authorised organiser view or summary for catering/accessibility planning. |
| Post-event content available | Content link added or event status changed | Send follow-up message with content links. |
| Feedback request | Event ended or organiser action | Send feedback link to attendees. |
| Retention action | Scheduled or event closed | Remove, anonymise or flag sensitive attendee requirement data according to agreed retention policy. |

## Implementation Approach

Delivery should follow a phased model.

### Phase 1 - MVP

- Confirm data ownership and product ownership.
- Confirm licensing assumptions and connector constraints.
- Confirm sensitive data handling and retention rules.
- Build core SharePoint lists and libraries.
- Build organiser app screens for event, agenda, logistics, registration and communications management.
- Build attendee registration and event information screens.
- Build Power Automate flows for invitations, confirmations, reminders, follow-up and feedback.
- Configure role-based access and SharePoint permissions.
- Test security, usability, accessibility and operational support processes.
- Promote through standard Power Platform environment controls.

### Phase 2 - Enhancements

- Add QR or code-based check-in if approved.
- Add live agenda updates and attendee event-day features.
- Add richer dashboards and reporting.
- Add integrations justified by business value and licensing approval.

## Target Operating Model

The operating model should define:

- Business service owner.
- Product owner.
- Application support team.
- Power Platform and SharePoint service wrapper ownership.
- Support path for incidents and enhancement requests.
- Process for adding, refining or retiring capabilities.
- Data owner and data steward responsibilities.
- Retention and archival responsibilities.

Expected service characteristics:

- Availability should align with standard Microsoft 365 service availability.
- Recovery expectations should align with Power Platform and SharePoint Online resilience characteristics.
- Performance expectations are moderate and typical of an internal workflow application.
- SharePoint list indexing and filtered views should be used as event history grows.

## Governance Dependencies

Before production release, confirm:

- Data ownership.
- Business ownership.
- Support ownership.
- Licensing assumptions.
- Security review outcome.
- Privacy assessment outcome.
- SharePoint information architecture.
- Environment strategy and release process.
- Retention and archival policy.
- Approved connector usage.

## Glossary

| Term | Meaning |
| --- | --- |
| MVP | Minimum viable product: the smallest practical release that delivers meaningful business value. |
| Power Apps | Microsoft low-code application platform used to build the front-end user experience. |
| Power Automate | Microsoft workflow automation service used for notifications, reminders and process automation. |
| Entra ID | Microsoft identity platform used for authentication, group-based access control and Microsoft 365 integration. |
| SharePoint Online | Microsoft 365 service used for lists, document libraries and controlled storage. |
| RSVP | Attendee response indicating whether they plan to attend. |
