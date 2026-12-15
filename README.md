<p align="center">
  <img src="docs/assets/unicom-logo.png" alt="UniCom Logo" width="140" />
</p>

<h1 align="center">UniCom — University Community App</h1>

<p align="center">
  A centralized, verified campus community and marketplace platform built exclusively for students, employees, organizations, and administrators of <strong>Manuel S. Enverga University Foundation (MSEUF)</strong>.
</p>

Developed as a group project for **Software Engineering 1 & 2**, UniCom replaces fragmented social media groups, informal buy-and-sell chats, and physical bulletin boards with one trusted, university-scoped web application — supporting **UN SDG 8 (Decent Work and Economic Growth)** and **UN SDG 16 (Peace, Justice, and Strong Institutions)**.

---

## UI Previews

### User Application (Mobile-First Responsive Web)

| Login | Home Feed | Organizations | Marketplace | Community Pages |
| :---: | :---: | :---: | :---: | :---: |
| <img src="docs/assets/screen-login.png" alt="Login Screen" width="160" /> | <img src="docs/assets/screen-home.png" alt="Home Feed Screen" width="160" /> | <img src="docs/assets/screen-organizations.png" alt="Organizations Screen" width="160" /> | <img src="docs/assets/screen-marketplace.png" alt="Marketplace Screen" width="160" /> | <img src="docs/assets/screen-pages.png" alt="Pages Dashboard Screen" width="160" /> |

### Admin Console (Desktop Web)

**Overview Dashboard**  
<img src="docs/assets/admin-overview.png" alt="Admin Console Overview" width="800" />

**Post & Activity Review (Moderation Queue)**  
<img src="docs/assets/admin-moderation.png" alt="Admin Console Moderation Queue" width="800" />

---

## Core Features

### User Application (Mobile-First Responsive Web)
- **MSEUF Email OTP Authentication:** Student and Employee registration validated against the university directory and verified via 6-digit MSEUF Outlook email OTP.
- **Campus Feed (Official Announcements):** Role-gated official announcements, events, and scholarship updates from administrators, employees, and recognized organization officers.
- **Social Feed (Community Posts):** Text and image posts, comments, reactions, reposts, and public/private visibility controls.
- **Organizations:** Directory of recognized University and Department organizations (`Overview`, `Officers`, `Requirements`, `Activities`) with recruitment postings and member applications.
- **Community Pages:** User-created clubs and interest communities with `Owner`, `Admin`, and `Member` roles, invitations, and public/private visibility settings.
- **Campus Marketplace & Ratings:** Peer-to-peer listings by category (`Foods`, `Services`, `Rentals`, `Electronics`, `Art & Craft`, `For Sale`) and transaction type (`buy`, `sell`, `lend`, `rent`, `hire`) in PHP (`₱`), listing-linked messaging, and post-transaction ratings/reviews (no in-app payment processing).
- **Real-Time Messaging:** 1-on-1 user, buyer-seller, and organization conversations without manual refresh.
- **Global Search & Multi-Layer Filters:** Unified search across announcements, posts, organizations, pages, and marketplace listings.
- **Notifications:** Categorized (`All`, `Announcement`, `Social`, `Organization`) real-time alerts with read/unread states and preferences.

### Admin Console (Desktop Web)
- **Overview:** High-priority report focus, pending page/organization verifications, and recent administrative activity.
- **Organizations & Pages:** Status filtering (`All`, `Pending verification`, `On hold`, `Banned`), detailed inspection (`Officers`, `Documents`, `Posts & activities`, `Audit history`), and a 3-step **Create an Organization** wizard.
- **Users:** Student/employee account KPIs, activity inspection, audited profile editing, and ban/restore actions.
- **Post & Activity Review:** Priority-sorted moderation queue (`Reports`, `Activities`, `Resolved`, `My reviews`) with dismiss, remove, warn, and suspend actions.
- **Officer Access:** Management of active officers, pending access requests, expiring terms, and revocations backed by an immutable audit trail.

---

## Tech Stack

- **Frontend:** React (responsive mobile-first user UI + `1440px` desktop Admin Console)
- **Backend & Database:** Supabase (PostgreSQL with Row-Level Security, Auth, Realtime, Storage)
- **Design System:** Maroon, White, and Gold MSEUF palette with Liquid Glass notification UI

---

## Documentation & Design

- **Software Requirements Specification (SRS v2.0):** [`docs/SRS_UniCom_v2.md`](docs/SRS_UniCom_v2.md)
- **Figma Prototype (`Highfed`):** [University Community App (SE)](https://www.figma.com/design/hZtD6U18LlpchD28XwFKKg/University-Community-App--SE-?node-id=2058-20616)

---

## Repository Structure

```text
Unicom/
├── docs/
│   ├── assets/             # Exported Figma logo & UI preview screens
│   └── SRS_UniCom_v2.md    # Finalized Software Requirements Specification & Mermaid models
├── .gitignore
└── README.md
```

---

## Project Team

**Manuel S. Enverga University Foundation — Software Engineering 1 & 2**

- Calayag, Siegfred Josh L.
- Robis, Alljin D.
- Salvan, Elija M.
- Sarmiento, Angelo James R.
