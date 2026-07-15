# 🎪 Events App

> A single, governed home for planning and running internal events — replacing the sprawl of email threads, spreadsheets, slide packs and "who's chasing catering?" checklists with one clean Power Platform experience.

Built as a **Power Apps Canvas App** on top of **Microsoft Dataverse**, the Events App gives organisers a beautiful, responsive, accessible cockpit for the whole event lifecycle: from first draft through agenda, speakers, suppliers and venues, all the way to attendee registration and post-event feedback.

---

## ✨ Why it exists

Internal event coordination is usually scattered across Outlook invites, shared spreadsheets, informal checklists and a lot of manual chasing. Information lives in five places, communications drift out of sync, and nobody has a single view of readiness.

The Events App fixes that with **one source of truth**:

- 📌 Plan events, agendas and sessions in one place
- 🎤 Coordinate speakers and suppliers with clear readiness tracking
- 🏛️ Track venues, capacity and logistics
- 🙋 Capture attendee registrations, dietary and accessibility needs
- 💬 Collect and summarise post-event feedback
- 🔎 See the whole picture at a glance from a KPI dashboard

---

## 🖥️ The app at a glance

The app is a **tablet-form-factor canvas app** with five purpose-built screens and a shared design system.

| Screen | What it does |
| --- | --- |
| **Dashboard** | KPI cards (events, upcoming, registrations, sessions), an upcoming-events gallery and quick actions. |
| **Events** | Searchable, status-filterable gallery of all events, with a create/edit dialog. |
| **Event Detail** | The command centre for one event — a tabbed workspace covering **Overview**, **Agenda**, **Registrations**, **Suppliers** and **Feedback**, each with inline add/edit dialogs. |
| **Speakers** | A speaker directory with profiles, contact preferences and an edit dialog. |
| **Venues** | A venue directory with capacity, facilities (parking / Wi‑Fi) and an edit dialog. |

### Design principles

- 🎨 **Material‑inspired, Fluent‑powered** — built on modern Fluent (v9) controls with a hand-tuned palette, generous spacing and soft elevation.
- 🌗 **Light & dark themes** — a single toggle swaps a named-formula palette (`LightPalette` / `DarkPalette`) applied consistently across every control via a global `gTheme`.
- 📐 **Responsive by construction** — auto-layout containers and gallery wrap counts adapt to the available space.
- 🪟 **Considered dialogs** — modals use a blurred, translucent overlay so context stays visible behind the task at hand.
- ♿ **Accessibility-minded** — semantic labels, keyboard focus and colour contrast are first-class concerns.

---

## 🧱 Architecture

```
┌─────────────────────────────────────────────┐
│              Power Apps Canvas App           │
│   Dashboard · Events · Event Detail ·        │
│           Speakers · Venues                  │
│   (Fluent v9 controls · themed · responsive) │
└───────────────────────┬─────────────────────┘
                        │  Power Fx
┌───────────────────────▼─────────────────────┐
│                   Dataverse                  │
│   events_event · events_session ·            │
│   events_registration · events_booking ·     │
│   events_speaker · events_sessionspeaker ·   │
│   events_venue · events_supplier ·           │
│   events_feedback  (+ config & later-phase)  │
└──────────────────────────────────────────────┘
```

- **Frontend:** Power Apps canvas app authored in the unpacked **`.pa.yaml`** source format (source-controllable, diff-friendly).
- **Data:** Microsoft Dataverse, all objects using the `events_` publisher prefix.
- **Identity & security:** Microsoft 365 / Entra ID, with Dataverse ownership, security roles and field-level security for sensitive attendee requirements.

### Data model (the nine tables the app binds to)

| Table | Purpose |
| --- | --- |
| `events_event` | Root record for each event's lifecycle. |
| `events_session` | Agenda items and breakout sessions. |
| `events_registration` | Attendee registrations, dietary & accessibility needs. |
| `events_booking` | Per-session attendee bookings. |
| `events_speaker` | Speaker profiles and contact preferences. |
| `events_sessionspeaker` | Session ↔ speaker assignments. |
| `events_venue` | Venues, capacity and facilities. |
| `events_supplier` | Supplier assignments and readiness. |
| `events_feedback` | Post-event ratings and comments. |

> The full schema — including choice sets, alternate keys, relationships, retention and the security model — lives in [`.github/instructions/dataverse-schema.md`](.github/instructions/dataverse-schema.md).

---

## 📁 Project structure

```
events-app/
├─ .github/
│  ├─ copilot-instructions.md            # Agent build brief
│  └─ instructions/
│     ├─ events-app-instructions.md      # High-level design & MVP scope
│     ├─ dataverse-schema.md             # Full Dataverse schema
│     └─ power-platform.md               # Environment, solution & prefix
├─ events-canvas-app/                    # Canvas app source (.pa.yaml)
│  ├─ App.pa.yaml                        # Theme system, globals, OnStart
│  ├─ Dashboard.pa.yaml
│  ├─ Events.pa.yaml
│  ├─ EventDetail.pa.yaml
│  ├─ Speakers.pa.yaml
│  └─ Venues.pa.yaml
├─ .gitignore
└─ README.md
```

---

## 🚀 Getting started

### Prerequisites

- A Power Platform environment with the **Events App (`EventsApp`)** solution and its Dataverse tables (see [`power-platform.md`](.github/instructions/power-platform.md)).
- Access to **Power Apps Studio** for the target environment.
- [.NET 10 SDK](https://dotnet.microsoft.com/) — required by the canvas authoring tooling used to validate the source.

### Working with the source

The screens are stored as unpacked `.pa.yaml` files, so they diff and review like any other code. A typical loop:

1. **Connect** to the app's coauthoring session in Power Apps Studio.
2. **Edit** the `.pa.yaml` files under `events-canvas-app/`.
3. **Validate** the whole directory (the authoring tooling compiles the Power Fx and reports errors/warnings).
4. **Save & Publish** in Power Apps Studio to deploy the app into the `EventsApp` solution.

> 💡 The `.pa.yaml` files are the source of truth; the packed `.msapp` is a build artefact and is intentionally git-ignored.

---

## 🧭 Roadmap

Deliberately kept out of the MVP, but designed for:

- 📱 QR / code-based check-in and event-day activity logging
- 🔔 In-event notifications and live agenda updates
- 🗺️ Wayfinding and audience participation links
- 📊 Real-time operational dashboards
- ✉️ Automated invitations, reminders and follow-ups via Power Automate & Outlook

---

## 🔒 A note on data & privacy

Attendee requirement data (dietary, accessibility, and similar) is sensitive. The schema mandates **field-level security**, least-privilege access and retention/anonymisation controls. Please respect these when extending the app.

---

## 🤝 Contributing

This is an internal solution. When contributing:

- Keep all new Dataverse objects on the `events_` prefix.
- Validate the canvas source compiles cleanly before opening a PR.
- Match the existing theme system (`gTheme`) rather than hard-coding colours.
- Favour accessible labels and keyboard-friendly interactions.

---

<sub>Crafted for Group IT event organisers • Power Apps + Dataverse • themed, responsive and accessible by design.</sub>
