# Software Requirements Specification (SRS)
## for UniCom — University Community App

**Version:** 2.0 (Finalized Draft)  
**Prepared by:**  
- Calayag, Siegfred Josh L.  
- Robis, Alljin D.  
- Salvan, Elija M.  
- Sarmiento, Angelo James R.  

**Institution:** Manuel S. Enverga University Foundation (MSEUF)  
**Course:** Software Engineering 1 & 2  
**Date:** December 15, 2026  

---

## Revision History

| Name | Date | Reason for Changes | Version |
| :--- | :--- | :--- | :--- |
| Draft | 09-03-2026 | First draft of SRS | 1.0 |
| Finalized Draft | 12-15-2026 | Aligned SRS with Figma `Highfed` prototype; finalized tech stack (React + Supabase); replaced v1 OCR with MSEUF Email OTP + dummy directory; added Community Pages, Real-Time Messaging, and 5-module Admin Console; completed Sections 1.5, 5, 6, and Appendices A–C | 2.0 |

---

## Table of Contents

1. [Introduction](#1-introduction)
   - 1.1 Purpose
   - 1.2 Document Conventions
   - 1.3 Intended Audience and Reading Suggestions
   - 1.4 Product Scope
   - 1.5 References
2. [Overall Description](#2-overall-description)
   - 2.1 Product Perspective
   - 2.2 Product Functions
   - 2.3 User Classes and Characteristics
   - 2.4 Operating Environment
   - 2.5 Design and Implementation Constraints
   - 2.6 User Documentation
   - 2.7 Assumptions and Dependencies
3. [External Interface Requirements](#3-external-interface-requirements)
   - 3.1 User Interfaces
   - 3.2 Hardware Interfaces
   - 3.3 Software Interfaces
   - 3.4 Communications Interfaces
4. [System Features](#4-system-features)
   - 4.1 Account Registration and Email OTP Verification
   - 4.2 Official Announcements (Campus Feed)
   - 4.3 Community Posts and Interactions (Social Feed)
   - 4.4 Organization Discovery and Recruitment
   - 4.5 Community Pages
   - 4.6 Marketplace and Transaction Ratings
   - 4.7 Real-Time Messaging
   - 4.8 Search and Filtering
   - 4.9 Notifications
   - 4.10 Admin Console and Moderation
5. [Other Nonfunctional Requirements](#5-other-nonfunctional-requirements)
   - 5.1 Performance Requirements
   - 5.2 Safety Requirements
   - 5.3 Security Requirements
   - 5.4 Software Quality Attributes
   - 5.5 Business Rules
6. [Other Requirements](#6-other-requirements)
- [Appendix A: Glossary](#appendix-a-glossary)
- [Appendix B: Analysis Models](#appendix-b-analysis-models)
- [Appendix C: To Be Determined (TBD) and Follow-Up List](#appendix-c-to-be-determined-tbd-and-follow-up-list)

---

## 1. Introduction

### 1.1 Purpose
This Software Requirements Specification (SRS) defines the functional and nonfunctional requirements for **UniCom** (University Community App, working title) v1.0, developed exclusively for **Manuel S. Enverga University Foundation (MSEUF)** as a group project for **Software Engineering 1 and 2**.

This document serves as the authoritative reference for developers, project advisers, system analysts, testers, and university stakeholders. It specifies expected system behavior, interface contracts, constraints, quality attributes, and data models to ensure that the implemented system matches both stakeholder goals and the approved Figma high-fidelity (`Highfed`) prototype.

UniCom centralizes campus communication, official university announcements, organization discovery and recruitment, user-created community pages, a campus marketplace with post-transaction ratings, real-time messaging, search and filtering, notifications, and an administrative governance console.

### 1.2 Document Conventions
- **Bold text** highlights key system names, user roles, and defined terms (e.g., **UniCom**, **Manuel S. Enverga University Foundation**).
- Requirements use hierarchical numbering (`FR-4.1.3.1` for Functional Requirements, `NFR-5.1.1` for Nonfunctional Requirements, `BR-1` for Business Rules) to support traceability across design, implementation, and testing.
- Feature priorities are labeled explicitly as **High**, **Medium**, or **Low**. Dependencies between features (e.g., email OTP verification prior to account activation) are stated directly in the requirement text.
- The modal verb **shall** denotes a mandatory requirement; **may** denotes an optional or configurable behavior.

### 1.3 Intended Audience and Reading Suggestions
- **Developers:** Use Sections 3, 4, 5, 6, and Appendix B (ERD and sequence models) as the technical blueprint for implementing the React frontend and Supabase backend.
- **Project Adviser / Instructor:** Use Sections 1, 2, 4, and Appendix C to evaluate scope alignment, completeness, and academic deliverables.
- **Testers / QA:** Use the Stimulus/Response sequences and numbered requirements in Sections 4 and 5 to build functional, security, and usability test cases.
- **End Users (Students, Employees, Organization Officers, Administrators):** Use Sections 1.4, 2.2, 2.3, and 3.1 to understand platform capabilities and roles.

### 1.4 Product Scope
**UniCom** is a responsive, web-based community and campus marketplace platform exclusive to verified students and employees of **Manuel S. Enverga University Foundation**.

The platform integrates two core pillars into one verified environment:
1. **Campus Community & Governance:** Official university and department announcements (`Campus Feed`), student/employee discussions (`Social Feed`), official organization directories and recruitment, user-created community **Pages**, real-time messaging, and a desktop **Admin Console** for university oversight.
2. **Campus Marketplace:** A trusted peer-to-peer board where verified MSEUF members can buy, sell, lend, rent, or hire products and services in Philippine Pesos (₱), coordinate via listing-linked messaging, and rate counterparts after completed transactions. UniCom does not process financial payments.

By replacing scattered public social media groups, informal chats, and physical bulletin boards with a private, verified university ecosystem, UniCom supports MSEUF's alignment with **UN SDG 8 (Decent Work and Economic Growth)** and **UN SDG 16 (Peace, Justice, and Strong Institutions)**.

### 1.5 References
1. IEEE Std 830-1998, *IEEE Recommended Practice for Software Requirements Specifications*.
2. Wiegers, K., & Beatty, J. (2013). *Software Requirements* (3rd ed.). Microsoft Press.
3. UniCom Figma Design File — *University Community App (SE)*, `Highfed` Page (`fileKey: hZtD6U18LlpchD28XwFKKg`).
4. React Documentation — https://react.dev/
5. Supabase Documentation (Auth, PostgreSQL, Row-Level Security, Realtime, Storage) — https://supabase.com/docs
6. Republic Act No. 10173 — *Data Privacy Act of 2012* (Philippines).
7. United Nations Sustainable Development Goals (SDG 8 & SDG 16) — https://sdgs.un.org/goals

---

## 2. Overall Description

### 2.1 Product Perspective
UniCom is a new, self-contained responsive web application that consolidates fragmented campus channels into a single verified system:
- **Informal Social Commerce:** Replaces unverified public social media buy-and-sell groups where students and employees face scam risks.
- **Fragmented Organizational Communication:** Replaces scattered group chats, social pages, and printed bulletin boards used by student councils, academic organizations, and university offices.

For v1.0, UniCom connects a university-scoped authentication flow (MSEUF Outlook email OTP cross-checked against a curated dummy directory of enrolled students and employees) to a unified Supabase backend serving both the mobile-first user interface and the desktop Admin Console.

### 2.2 Product Functions
UniCom provides ten core functional modules (detailed in Section 4):
1. **Account Registration and Email OTP Verification:** Student/employee onboarding via MSEUF school email, student/employee number validation against the directory, and 6-digit Outlook email OTP verification.
2. **Official Announcements (`Campus Feed`):** Role-gated publishing of official university, department, and organization announcements with category and urgency tags.
3. **Community Posts and Interactions (`Social Feed`):** Text and image posting, comments, reactions, reposts, editing/deletion, and public/private visibility controls.
4. **Organization Discovery and Recruitment:** Directory of official university and department organizations (`Overview`, `Officers`, `Requirements`, `Activities`) plus recruitment postings and application workflows.
5. **Community Pages:** User-created club, creative, or interest spaces with `Owner`, `Admin`, and `Member` roles, member invitations, access management, and public/private visibility.
6. **Marketplace and Transaction Ratings:** Peer-to-peer listings by category (`Foods`, `Services`, `Rentals`, `Electronics`, `Art & Craft`, `For Sale`) and transaction type (`buy`, `sell`, `lend`, `rent`, `hire`), listing-linked messaging, and post-transaction user ratings/reviews.
7. **Real-Time Messaging:** Direct user-to-user, buyer-to-seller, and user-to-organization conversations delivered in real time without page refresh.
8. **Search and Filtering:** Global search across announcements, community posts, organizations, pages, and marketplace listings with multi-layer filters.
9. **Notifications:** Tabbed (`All`, `Announcement`, `Social`, `Organization`) real-time alerts with read/unread states and user preferences.
10. **Admin Console and Moderation:** Desktop governance portal with five modules: `Overview`, `Organizations / Pages`, `Users`, `Post & Activity Review`, and `Officer Access`, backed by an immutable audit trail.

### 2.3 User Classes and Characteristics

| User Class | Description | Typical Usage | Key Needs |
| :--- | :--- | :--- | :--- |
| **Student User** | Verified MSEUF student browsing feeds, joining organizations/pages, and transacting in the marketplace. | Daily to weekly | Fast email OTP sign-up, clear separation of official vs. social posts, safe campus commerce, responsive mobile UI. |
| **Employee User** | Verified MSEUF faculty or staff reading/posting department announcements and occasionally using the marketplace. | Weekly | Clear official-content distinction, straightforward announcement publishing, department targeting. |
| **Organization / Council Officer** | Verified student representative of an official university or department organization. | Regular (especially during recruitment and events) | Tools to edit organization profiles, post official announcements, publish recruitment drives, and accept/reject applicants. |
| **Page Owner / Admin** | Any verified user who creates or is granted admin access to a user-created Community Page. | Regular | Dashboard to manage page details, invite members, assign `Admin`/`Member` roles, and control visibility. |
| **Marketplace Buyer / Seller** | Any verified user listing or inquiring about products/services. | Frequent | Quick listing creation, category/price filtering, listing-tied chat, seller ratings, and fraud reporting. |
| **University Administrator / Moderator** | Authorized university staff operating the desktop Admin Console. | On-demand and daily review | Priority moderation queue, organization/page verification, officer access lifecycle, user ban/restore tools, and full audit logging. |

### 2.4 Operating Environment
- **Platform:** Responsive React web application with two tailored layouts:
  - **User Experience:** Mobile-first responsive interface (designed at `402×874` and adaptive to tablets and desktops).
  - **Admin Console:** Desktop web interface (designed at `1440px` width).
- **Supported Browsers:** Current versions of Google Chrome, Mozilla Firefox, Apple Safari, and Microsoft Edge on Windows, macOS, Android, and iOS.
- **Backend Environment:** Supabase cloud platform (PostgreSQL database with Row-Level Security, Supabase Auth, Supabase Realtime, Supabase Storage, and Edge Functions). Active internet connectivity is required for all core operations.

### 2.5 Design and Implementation Constraints
- **Academic Project Scope:** Built by a four-student team for Software Engineering 1 and 2 under semester schedule and budget limits.
- **University Exclusivity & Dummy Directory:** Registration is restricted to MSEUF email addresses and validated against a curated dummy student/employee directory in v1.0 (as live university registrar API integration is unavailable for an academic project). OCR-based ID scanning is deferred out of v1.0.
- **Data Privacy:** Personally identifiable information (full name, MSEUF email, student/employee number, department) must be protected in accordance with the **Data Privacy Act of 2012 (RA 10173)**.
- **No Financial Processing:** UniCom must not store payment credentials, process online payments, or hold escrow funds.
- **Language & Locale:** Primary UI language is English; user-generated content may be in English or Tagalog/Filipino. Currency is Philippine Peso (`₱` / PHP) and timestamps use `Asia/Manila` (UTC+8).

### 2.6 User Documentation
Documentation is delivered digitally within the application:
- **In-App Onboarding Walkthrough:** Four-step onboarding sequence (`Onboarding Screen 1–4`) introducing UniCom's feeds, organizations, and marketplace to first-time users.
- **Help / About Section:** Accessible from `Settings -> About`, covering account verification, posting guidelines, marketplace safety, and reporting.
- **Admin Console Guide:** Inline guidance and audit-reason prompts inside the desktop Admin Console for reviewing reports, verifying organizations/pages, and managing officer access.

### 2.7 Assumptions and Dependencies
- **Dummy University Records:** Because live MSEUF registrar access is unavailable, v1.0 uses a seeded dummy student/employee directory table in Supabase to validate student/employee numbers and departments.
- **MSEUF Outlook Email Access:** Users can access their university Outlook inbox to retrieve 6-digit verification and password-reset codes.
- **Third-Party Cloud Availability:** System availability depends on Supabase (Auth, Database, Realtime, Storage) and email delivery infrastructure.
- **Administrative Designation:** University administrators and initial organization officers are seeded or designated via the Admin Console.
- **Internet Connectivity:** Users have internet-connected devices capable of running a modern web browser.

---

## 3. External Interface Requirements

### 3.1 User Interfaces
UniCom follows the Figma `Highfed` prototype using User-Centered Design and MSEUF's **maroon, white, and gold** visual identity, including the **Liquid Glass** notification panel style.

#### Primary User Navigation (Mobile-First Responsive Web)
Bottom navigation bar (adapting to sidebar/top nav on larger viewports):
1. **Home** — Unified feed with `Campus Feed` (official) and `Social Feed` (community), global search, filter controls, and `+` create menu (`Post Sheet` / `List Item`).
2. **Organization** — Featured University and Department organizations, full directory, and 4-tab detail view (`Overview`, `Officers`, `Requirements`, `Activities`).
3. **Marketplace** — Category strip (`Foods`, `Services`, `Rentals`, `Electronics`, `Art & Craft`, `For Sale`), item cards with PHP pricing and `Sold Out` badge, item detail screens, `List Item` modal, and post-transaction rating flow.
4. **Message** — Real-time conversation inbox and chat screen (`Messaging Screen` and `Messaging Screen (Convo)`).
5. **Profile** — User profile, activity/posts, **Your Pages** (`Create a page`, `Page dashboard`, `Invite members`, `Invitations sent`, `People & access`, `Page settings`), and **Settings** (`Edit profile`, `Change password`, `About`).

#### Admin Console Navigation (Desktop `1440px`)
Persistent left sidebar (`UNIVERSITY ADMINISTRATION`) with top search bar:
1. **Overview** — Community metrics, today's high-priority reports, pending page verifications, and recent administrative activity log.
2. **Organizations** — Tabbed table (`All pages`, `Pending verification`, `On hold`, `Banned`), `Organization Details` (`Officers`, `Documents`, `Posts & activities`, `Audit history`), and 3-step `Create an Organization` wizard (`01 Organization details`, `02 Recognition review`, `03 Officer access`).
3. **Users** — Student/employee account KPIs (`Active`, `Banned`, `Organization officers`), searchable directory, and `Student account` detail view with audited editing and ban/restore controls.
4. **Post & Activity Review** — Priority-sorted moderation queue (`Reports`, `Activities`, `Resolved`, `My reviews`).
5. **Officer Access** — Officer access lifecycle dashboard (`Active officers`, `Pending requests`, `Expiring soon`, `Revoked`).

#### Reusable UI Components
Search bars, profile avatars, notification bell/badges, post cards, organization cards, marketplace listing cards, filter chips, bottom sheets, skeleton loading screens, inline error states, and confirmation dialogs.

### 3.2 Hardware Interfaces
No specialized hardware is required beyond a standard desktop, laptop, tablet, or smartphone with a modern web browser and internet connection. Optional browser-mediated hardware access includes:
- **Camera:** Capturing profile photos, post images, or marketplace item photos on mobile browsers.
- **File / Photo Storage:** Selecting and uploading images (JPEG, PNG, WebP) and organization requirement documents (PDF).
- **System Notifications:** Browser Push / Web Notification API alerts where supported and permitted by the user.

### 3.3 Software Interfaces
- **Frontend:** React (JavaScript/TypeScript), HTML5, CSS3, responsive layout system, React Router, and state/query management.
- **Backend-as-a-Service (Supabase):**
  - **Supabase Auth:** Email/password authentication, 6-digit email OTP verification, JWT session management, and password recovery.
  - **Supabase PostgreSQL:** Relational storage for users, directory records, posts, comments, reactions, announcements, organizations, pages, memberships, marketplace listings, ratings, messages, notifications, reports, and audit logs, enforced by **Row-Level Security (RLS)**.
  - **Supabase Realtime:** WebSocket subscriptions for live messaging, notification badges, and feed/moderation updates.
  - **Supabase Storage:** Bucketed object storage for avatars, post media, marketplace photos, and organization documents with MIME/size validation.
  - **Email Delivery (SMTP / Supabase Auth Email):** Transactional delivery of 6-digit OTPs, password reset links, and critical account notices to MSEUF Outlook addresses.

### 3.4 Communications Interfaces
- **Protocol:** All client-server traffic shall use **HTTPS (TLS 1.2+)** for REST/RPC calls and **WSS (Secure WebSockets)** for Supabase Realtime.
- **Data Format:** UTF-8 JSON payloads for API requests/responses; multipart/form-data for binary media uploads.
- **Resilience:** The frontend shall detect offline/disconnected states, display a non-destructive connection banner, and perform automatic retry with backoff for transient network failures.

---

## 4. System Features

### 4.1 Account Registration and Email OTP Verification
#### 4.1.1 Description and Priority
Allows MSEUF students and employees to create and verify accounts using their institutional Outlook email, student or employee number, and a 6-digit email OTP, cross-checked against the seeded university directory. **(High Priority)**

#### 4.1.2 Stimulus/Response Sequence
1. User selects **Create Account** and chooses **Account Type** (`Student` or `Employee`) → System displays the matching form (`student number` or `employee number`, full name, MSEUF school email, password, confirm password, Terms & Privacy checkbox).
2. User submits valid registration details → System validates MSEUF email format and checks the student/employee number against the university directory table, then sends a 6-digit OTP to the user's Outlook email and advances to Step 2 (`Verify`).
3. User enters the valid 6-digit OTP → System verifies the code, activates the account, assigns the verified role (`Student` or `Employee`), and displays Step 3 (`Account Created!`).
4. User enters an invalid or expired OTP → System rejects verification and displays an error with a **Resend Code** option (enabled after a 60-second cooldown).
5. User submits a non-MSEUF email or an unmatched/already-registered student/employee number → System rejects submission and shows a specific validation error.
6. User clicks **Forgot password?** on Login → System sends a password recovery link/code to the registered MSEUF email.

#### 4.1.3 Functional Requirements
- **FR-4.1.3.1:** The system shall allow new users to register as either `Student` or `Employee` by providing full name, MSEUF school email, student/employee number, and password.
- **FR-4.1.3.2:** The system shall require explicit acceptance of the Terms of Service and Privacy Policy before account creation.
- **FR-4.1.3.3:** The system shall restrict registration to valid MSEUF email domains and cross-check the submitted student/employee number against the university directory dataset.
- **FR-4.1.3.4:** The system shall send a 6-digit numeric OTP to the user's MSEUF email, valid for 10 minutes, with a 60-second cooldown before **Resend Code** is re-enabled.
- **FR-4.1.3.5:** The system shall not activate an account or grant access to platform feeds until email OTP verification succeeds.
- **FR-4.1.3.6:** The system shall provide email/password login, logout, password change (in Settings), and email-based password recovery.

---

### 4.2 Official Announcements (Campus Feed)
#### 4.2.1 Description and Priority
Provides a dedicated, authoritative `Campus Feed` where authorized university administrators, employees (for department notices), and verified organization officers publish official announcements, events, and scholarship updates. **(High Priority)**

#### 4.2.2 Stimulus/Response Sequence
1. Authorized user opens the announcement composer and submits an announcement with category/urgency tag → System publishes it to `Campus Feed` and dispatches notifications to matching department or organization members.
2. Unauthorized user (e.g., regular student) attempts to publish an official announcement → System blocks the request at both UI and database RLS levels and returns a permission error.
3. Author edits or deletes a previously published announcement → System updates or removes the announcement immediately and cancels any undelivered notifications.

#### 4.2.3 Functional Requirements
- **FR-4.2.3.1:** The system shall restrict creation of official announcements to verified `Administrator`, `Employee`, and `Organization Officer` accounts (enforced via backend RLS).
- **FR-4.2.3.2:** The system shall allow authors to tag announcements by category (e.g., Academic, Event, Scholarship, Organization) and urgency level (`Normal`, `Important`, `Urgent`).
- **FR-4.2.3.3:** The system shall display official announcements in the `Campus Feed` in reverse chronological order, visually distinct from `Social Feed` posts.
- **FR-4.2.3.4:** The system shall notify verified users whose department or followed organization matches a newly published announcement.
- **FR-4.2.3.5:** The system shall allow authors to edit or delete their own announcements after publishing.

---

### 4.3 Community Posts and Interactions (Social Feed)
#### 4.3.1 Description and Priority
Enables verified students, employees, organizations, and pages to publish text/image posts on the `Social Feed` and interact via comments, reactions, and reposts. **(Medium Priority)**

#### 4.3.2 Stimulus/Response Sequence
1. Verified user opens `Post Sheet`, enters text (up to 1,000 characters) and/or attaches images (up to 5 MB each), and submits → System publishes the post to `Social Feed`.
2. Organization officer or Page owner/admin sets post visibility to `Public` or `Private` → System displays `Public` posts to all verified users and restricts `Private` posts to accepted members only.
3. User reacts to or comments on a post → System updates interaction counts and notifies the post author.
4. User reposts an existing post → System creates a new feed entry referencing the original post.
5. User exceeds text or image size/format limits → System rejects the upload and displays the violated limit.
6. Author edits or deletes their post or comment → System immediately updates or removes it from the feed.

#### 4.3.3 Functional Requirements
- **FR-4.3.3.1:** The system shall allow verified users to create posts containing up to 1,000 characters of text and/or up to 4 images (JPEG, PNG, or WebP, maximum 5 MB per image).
- **FR-4.3.3.2:** The system shall allow verified users to comment on, react to, and repost community posts.
- **FR-4.3.3.3:** The system shall notify the post author when their post receives a new comment or reaction.
- **FR-4.3.3.4:** The system shall allow original authors to edit or delete their own posts and comments.
- **FR-4.3.3.5:** The system shall allow organization officers and page owners/admins to set post visibility to `Public` (all verified users) or `Private` (members only).
- **FR-4.3.3.6:** The system shall reject any post or media upload exceeding the 1,000-character or 5 MB / supported-format limits and display a clear error message.

---

### 4.4 Organization Discovery and Recruitment
#### 4.4.1 Description and Priority
Provides a structured directory of official university and department organizations, along with recruitment postings and membership application management. **(Medium Priority)**

#### 4.4.2 Stimulus/Response Sequence
1. User opens `Organization` screen → System displays featured University and Department organizations plus a searchable directory.
2. User selects an organization → System shows four tabs: `Overview`, `Officers`, `Requirements` (with downloadable files), and `Activities`.
3. Organization officer publishes a recruitment drive → System displays the open recruitment period and application option to verified students.
4. Student submits an application (even if already an officer or member of another organization) → System routes the application to the organization's officer view.
5. Officer accepts or rejects an application → System updates status, notifies the applicant, and adds accepted applicants to the organization's member list.
6. Non-officer attempts to edit organization details or member list → System denies the request.

#### 4.4.3 Functional Requirements
- **FR-4.4.3.1:** The system shall display a directory of all recognized MSEUF organizations categorized as `University` or `Department` organizations.
- **FR-4.4.3.2:** Each organization profile shall present `Overview` (mission, handle, description), `Officers`, `Requirements` (including downloadable requirement files), and `Activities`.
- **FR-4.4.3.3:** The system shall allow verified organization heads and officers to create, edit, and close recruitment postings.
- **FR-4.4.3.4:** The system shall allow any verified student to apply to an open recruitment posting regardless of existing memberships or officer roles in other organizations.
- **FR-4.4.3.5:** The system shall allow officers to review, accept, or reject applications and automatically notify applicants of the decision.
- **FR-4.4.3.6:** The system shall maintain each organization's member list and profile details, editable only by its authorized officers or a University Administrator.

---

### 4.5 Community Pages
#### 4.5.1 Description and Priority
Allows verified users to create and manage unofficial clubs, creative groups, or interest communities (`Pages`), distinct from university-recognized Organizations, with role-based access and invitation workflows. **(Medium Priority)**

#### 4.5.2 Stimulus/Response Sequence
1. User opens `Your pages` and taps **Create a page** → System collects page photo, page name, category (e.g., `Arts & Community`), short description, and visibility (`Public` or `Private`), then creates the page with the creator as `Owner`.
2. Page `Owner` or `Admin` opens `Page dashboard` → `Invite members`, selects verified users, chooses role (`Member` or `Admin`), and taps **Send invitations** → System creates pending invitations and notifies recipients.
3. Invited user accepts invitation → System adds them to the page with the assigned role.
4. Page `Owner` or `Admin` opens `People & access` → System lists current members with roles (`Owner`, `Admin`, `Member`) and `Pending invitations` with a **Cancel** option.
5. Page `Owner` or `Admin` updates visibility or invitation permissions in `Page settings` → System saves and enforces the updated rules immediately.

#### 4.5.3 Functional Requirements
- **FR-4.5.3.1:** The system shall allow any verified user to create a Community Page with a photo, name, category, description, and visibility setting (`Public` or `Private`).
- **FR-4.5.3.2:** The system shall support three page roles: `Owner` (full control), `Admin` (manage page details, members, and invitations), and `Member` (view/participate without admin rights).
- **FR-4.5.3.3:** The system shall allow Page Owners and Admins to search verified users, send role-specific invitations (`Member` or `Admin`), view pending invitations, and cancel pending invitations.
- **FR-4.5.3.4:** Users shall only become members of a page after explicitly accepting an invitation (or joining a `Public` page where open joining is enabled).
- **FR-4.5.3.5:** The system shall provide a `Page settings` view for updating visibility (`Public`/`Private`), invitation permissions, and page profile details.
- **FR-4.5.3.6:** The system shall visually distinguish user-created Community Pages from university-recognized Official Organizations.

---

### 4.6 Marketplace and Transaction Ratings
#### 4.6.1 Description and Priority
Provides a verified campus marketplace where MSEUF students and employees can list, browse, filter, negotiate, and rate peer-to-peer product and service transactions without in-app payment processing. **(High Priority)**

#### 4.6.2 Stimulus/Response Sequence
1. Verified user opens `List Item`, uploads photos (max 5 MB each), enters title, PHP price, category (`Foods`, `Services`, `Rentals`, `Electronics`, `Art & Craft`, `For Sale`), transaction type (`buy`, `sell`, `lend`, `rent`, `hire`), optional brand/condition, and description → System publishes the listing to the Marketplace feed.
2. Buyer taps a listing card → System opens the item detail view showing seller info, price, description, availability, and a **Message Seller** action.
3. Buyer taps **Message Seller** → System opens a real-time chat thread linked to that specific listing.
4. Seller marks a listing as `Sold Out` / unavailable, or edits/deletes it → System updates the listing badge or removes it from active browse/search results.
5. After marking a transaction complete, buyer and seller can submit a star rating (1–5) and short review → System attaches the rating to the counterpart's profile and recalculates their average score.
6. User flags a suspicious or fraudulent listing → System routes the report to the Admin Console moderation queue.

#### 4.6.3 Functional Requirements
- **FR-4.6.3.1:** The system shall allow verified users to create marketplace listings with photos (max 5 MB, JPEG/PNG/WebP), title, price in PHP (`₱`), description, optional brand/condition, and availability status (`Available`, `Sold Out`).
- **FR-4.6.3.2:** The system shall classify listings by both Figma category (`Foods`, `Services`, `Rentals`, `Electronics`, `Art & Craft`, `For Sale`) and transaction type (`buy`, `sell`, `lend`, `rent`, `hire`).
- **FR-4.6.3.3:** The system shall provide a listing-linked messaging channel between buyer and seller.
- **FR-4.6.3.4:** The system shall allow sellers to edit, mark as `Sold Out`, or delete their own listings.
- **FR-4.6.3.5:** The system shall allow participating users to submit one rating (1–5 stars) and optional text review (max 500 characters) per completed transaction, displayed on the reviewed user's profile.
- **FR-4.6.3.6:** The system shall allow users to report suspicious or fraudulent listings to the moderation queue.
- **FR-4.6.3.7:** The system shall not process, store, or facilitate any monetary payments or escrow transactions.

---

### 4.7 Real-Time Messaging
#### 4.7.1 Description and Priority
Enables verified users to communicate directly with peers, marketplace buyers/sellers, and organizations in real time without manual page refresh. **(High Priority)**

#### 4.7.2 Stimulus/Response Sequence
1. User opens `Message` tab → System displays a chronological list of active conversations with unread indicators and last-message previews.
2. User opens a conversation and sends a text message (or image up to 5 MB) → System persists the message in Supabase and pushes it to the recipient in real time via WebSocket.
3. Recipient is away from the conversation → System increments unread count and triggers a message notification.

#### 4.7.3 Functional Requirements
- **FR-4.7.3.1:** The system shall allow verified users to start and continue 1-on-1 conversations with other verified users, marketplace sellers/buyers, and organization representatives.
- **FR-4.7.3.2:** The system shall deliver and render new messages in real time without requiring a page reload.
- **FR-4.7.3.3:** The system shall persist message history, sender identity, timestamps, and read status.
- **FR-4.7.3.4:** The system shall allow users to report abusive messages or block/report a user from a conversation.

---

### 4.8 Search and Filtering
#### 4.8.1 Description and Priority
Provides a global search bar and composable filters across announcements, community posts, organizations, pages, and marketplace listings. **(Medium Priority)**

#### 4.8.2 Stimulus/Response Sequence
1. User enters a keyword in the global search bar → System returns matching results across all authorized feeds ranked by relevance and recency within 2 seconds.
2. User applies one or more filters (category, department, date range, marketplace category, transaction type, price range) → System applies all active filters simultaneously and updates results.
3. No items match → System displays a clear `"No results found"` empty state with a **Clear filters** action.

#### 4.8.3 Functional Requirements
- **FR-4.8.3.1:** The system shall provide a global search input accessible from the main navigation and Admin Console.
- **FR-4.8.3.2:** Global search shall query announcements, community posts, organizations, public pages, and active marketplace listings (excluding private content the user is not authorized to view).
- **FR-4.8.3.3:** The system shall support simultaneous multi-layer filtering by content category, department, and date range.
- **FR-4.8.3.4:** Marketplace search shall additionally support filtering by Figma category (`Foods`, `Services`, `Rentals`, `Electronics`, `Art & Craft`, `For Sale`), transaction type (`buy`, `sell`, `lend`, `rent`, `hire`), and PHP price range.
- **FR-4.8.3.5:** The system shall display a `"No results found"` state when zero results match and allow clearing individual or all active filters.

---

### 4.9 Notifications
#### 4.9.1 Description and Priority
Alerts users to relevant announcements, social interactions, marketplace messages, organization/page invitations, and moderation updates through a categorized notification center. **(Medium Priority)**

#### 4.9.2 Stimulus/Response Sequence
1. Trigger event occurs (comment, reaction, message, relevant announcement, application decision, page invite, or report resolution) → System creates a notification record and pushes a real-time badge update.
2. User opens `Notifications` (Liquid Glass panel) → System displays chronological items filterable by `All`, `Announcement`, `Social`, and `Organization`.
3. User marks notifications as read/unread or adjusts preferences in Settings → System persists states and applies preferences to future alerts.

#### 4.9.3 Functional Requirements
- **FR-4.9.3.1:** The system shall generate notifications for: post comments/reactions, marketplace/direct messages, department/organization announcements, recruitment application decisions, page invitations, and submitted report resolutions.
- **FR-4.9.3.2:** The system shall organize notifications into filterable tabs: `All`, `Announcement`, `Social`, and `Organization`.
- **FR-4.9.3.3:** The system shall allow users to mark individual notifications or all notifications as read or unread.
- **FR-4.9.3.4:** The system shall allow users to configure which notification categories they receive (in-app and email).

---

### 4.10 Admin Console and Moderation
#### 4.10.1 Description and Priority
Provides authorized university administrators with a desktop governance console (`1440px`) encompassing all five Figma modules: **Overview**, **Organizations / Pages**, **Users**, **Post & Activity Review**, and **Officer Access**. **(High Priority)**

#### 4.10.2 Stimulus/Response Sequence
1. Admin signs in and lands on **Overview** → System displays unresolved report counts, high-priority focus items, pending page/organization verifications, and recent administrative actions.
2. Admin opens **Organizations** → System lists all organizations and pages with status tabs (`All pages`, `Pending verification`, `On hold`, `Banned`). Admin can inspect `Organization Details` (`Officers`, `Documents`, `Posts & activities`, `Audit history`), approve/hold/ban pages, or launch the 3-step **Create an Organization** wizard (`Organization details` → `Recognition review` → `Officer access`).
3. Admin opens **Users** → System shows KPIs (`Student accounts`, `Active`, `Banned`, `Organization officers`). Admin selects a user to inspect `Personal information`, `Community activity`, and `Account history`, edit fields (requiring an audit reason), or ban/restore the account.
4. Admin opens **Post & Activity Review** → System shows the priority-sorted queue (`Reports`, `Activities`, `Resolved`, `My reviews`). Admin selects a report (e.g., `REP-1042`) and dismisses it, removes the content, or warns/suspends the offending user → System logs the action to the audit trail and notifies the reporting user.
5. Admin opens **Officer Access** → System displays `Active officers`, `Pending requests`, `Expiring soon`, and `Revoked` records. Admin approves pending requests, renews expiring access, or revokes officer privileges.

#### 4.10.3 Functional Requirements
- **FR-4.10.3.1 (Overview):** The Admin Console shall display real-time counts of open reports, high-priority reports, pending organization/page verifications, and a chronological log of recent administrative actions.
- **FR-4.10.3.2 (Organizations & Pages):** The system shall allow admins to filter organizations and pages by status (`Pending verification`, `Active`, `On hold`, `Banned`), inspect details/documents/audit history, change recognition status, and create new official organizations via a 3-step workflow.
- **FR-4.10.3.3 (Users):** The system shall allow admins to search and filter user accounts (`Active`, `Banned`), view activity and account history, edit account details with a mandatory audit reason, and ban or restore accounts.
- **FR-4.10.3.4 (Reporting & Moderation Queue):** The system shall allow verified users to report posts, comments, marketplace listings, messages, pages, or user profiles, routing all reports to the Admin Console's priority-sorted `Post & Activity Review` queue.
- **FR-4.10.3.5 (Moderation Actions):** The system shall allow admins to dismiss reports, remove reported content, or warn/suspend/ban the offending user, and shall notify the reporting user once their report is resolved.
- **FR-4.10.3.6 (Officer Access):** The system shall track officer role grants, pending officer requests, term expirations (`Expiring soon`), and revocations, allowing admins to approve, renew, or revoke officer permissions.
- **FR-4.10.3.7 (Audit Trail):** The system shall maintain an immutable audit log recording admin identity, target entity, action taken, mandatory reason, and UTC+8 timestamp for every administrative and moderation action.

---

## 5. Other Nonfunctional Requirements

### 5.1 Performance Requirements
- **NFR-5.1.1 (Page Load Time):** Initial application load on a standard 4G or campus Wi-Fi connection shall complete in **≤ 3 seconds** (with skeleton loading screens shown immediately for async feeds).
- **NFR-5.1.2 (Search Response):** Global search and multi-filter queries shall return results in **≤ 2 seconds** under normal campus load.
- **NFR-5.1.3 (Real-Time Delivery):** Chat messages and in-app notifications over Supabase Realtime shall appear on connected clients within **≤ 1 second** of server commit.
- **NFR-5.1.4 (OTP Email Dispatch):** Registration and password-reset OTP emails shall be queued and dispatched within **≤ 30 seconds** of request submission.
- **NFR-5.1.5 (Concurrency):** The backend shall support at least **500 concurrent active users** without degraded response times during peak campus periods (e.g., enrollment or organization recruitment week).
- **NFR-5.1.6 (Media Uploads):** Image uploads up to **5 MB** shall validate size and MIME type client-side before upload and complete within **≤ 5 seconds** on standard broadband.

### 5.2 Safety Requirements
- **NFR-5.2.1 (No Financial Liability):** The system shall display a campus safety notice in the Marketplace reminding users that UniCom does not process payments and recommending in-person on-campus exchanges.
- **NFR-5.2.2 (Destructive Action Safeguards):** Deleting posts, removing listings, banning users, or revoking officer access shall require an explicit confirmation dialog (and an audit reason for admin actions).
- **NFR-5.2.3 (Content Harm Mitigation):** Reported content removed by an administrator shall be hidden immediately from all feeds while retained in moderation records for auditability.
- **NFR-5.2.4 (Data Durability):** The Supabase PostgreSQL database shall maintain automated daily backups to prevent accidental data loss.

### 5.3 Security Requirements
- **NFR-5.3.1 (Transport Encryption):** All client-server and WebSocket communications shall be encrypted in transit using HTTPS / TLS 1.2+.
- **NFR-5.3.2 (Authentication & Passwords):** Passwords shall be hashed using Supabase Auth's standard cryptographic hashing (bcrypt/Argon2), never stored or logged in plaintext. Minimum password length shall be 8 characters.
- **NFR-5.3.3 (Role-Based Access Control & RLS):** Every PostgreSQL table shall enforce **Row-Level Security (RLS)** policies ensuring users can only read/write rows permitted by their verified role (`Student`, `Employee`, `Officer`, `Page Owner/Admin`, `Administrator`).
- **NFR-5.3.4 (OTP Abuse Prevention):** Email OTPs shall expire after **10 minutes**, enforce a **60-second resend cooldown**, and lock out after **5 consecutive failed attempts** for 15 minutes.
- **NFR-5.3.5 (Input Sanitization):** All user-submitted text, search queries, and filenames shall be sanitized/parameterized to prevent XSS, SQL injection, and path traversal.
- **NFR-5.3.6 (Data Privacy Compliance):** Personal data collected during registration (full name, MSEUF email, student/employee number, department) shall be minimized, protected against unauthorized exposure, and handled in compliance with **RA 10173 (Data Privacy Act of 2012)**.
- **NFR-5.3.7 (Immutable Audit Logs):** Moderation and administrative audit log entries shall be append-only; no user or administrator may edit or delete historical audit records through the application.

### 5.4 Software Quality Attributes
Prioritized from highest to lowest for v1.0:
1. **Security & Trust:** Strict MSEUF exclusivity, RLS enforcement, and accountable moderation are foundational to replacing informal social media.
2. **Usability:** Mobile-first clarity, consistent maroon/white/gold design language, skeleton loaders, and zero-training navigation for students and staff.
3. **Reliability & Availability:** Target **99% uptime** during academic semesters, with graceful offline error handling and automatic request retries.
4. **Portability / Responsiveness:** Seamless rendering across mobile browsers (`≥ 360px`), tablets, and desktop screens (`1440px+`) without requiring native app store installation.
5. **Maintainability:** Modular React component architecture and normalized Supabase PostgreSQL schema so SE 2 enhancements (e.g., future OCR or native wrapper) can be added cleanly.
6. **Testability:** Every functional requirement maps to verifiable acceptance criteria and isolated API/RLS test cases.

### 5.5 Business Rules
- **BR-1 (MSEUF Exclusivity):** Only individuals with a valid MSEUF Outlook email and a matching student/employee number in the directory may hold an active UniCom account.
- **BR-2 (Verified Access Only):** Unverified or banned accounts cannot view feeds, post content, message users, or browse the marketplace.
- **BR-3 (No In-App Payments):** All marketplace monetary exchanges occur off-platform at the users' discretion; UniCom only facilitates discovery, messaging, and post-transaction ratings.
- **BR-4 (Official vs. Community Separation):** Official announcements appear exclusively in `Campus Feed` and require `Administrator`, `Employee`, or `Organization Officer` privileges; regular user discussions appear in `Social Feed`.
- **BR-5 (Organizations vs. Pages):** Official **Organizations** require university recognition/approval via the Admin Console, whereas **Pages** may be created by any verified user for clubs or interest groups and are clearly labeled as community pages.
- **BR-6 (Multi-Organization Participation):** Being an officer or member of one organization does not restrict a student from applying to or joining other organizations or pages.
- **BR-7 (Accountable Administration):** Every admin user edit, ban/restore, organization hold/ban, and officer revocation requires a logged reason tied to the acting administrator's ID.
- **BR-8 (One Rating per Transaction):** Each buyer/seller pair may submit at most one rating/review per completed marketplace transaction.

---

## 6. Other Requirements

- **Database Requirements:** Hosted PostgreSQL via Supabase with normalized tables, foreign-key constraints, indexed search columns (`pg_trgm` or full-text search `tsvector`), and RLS policies enabled on all public-schema tables.
- **Legal and Institutional Compliance:** Must include MSEUF-aligned Terms of Service, Privacy Policy (RA 10173), and Community Guidelines accessible during sign-up and in `Settings -> About`.
- **Localization:** UI copy in English; prices formatted in Philippine Pesos (`₱`); dates and timestamps formatted in `Asia/Manila` (UTC+8).
- **Future Scope (Post-v1 / SE 2 Candidates):**
  - Optional OCR-based University ID / Registration Form verification integrated with live MSEUF registrar records.
  - Native mobile packaging (React Native / Expo or PWA push wrapper) if required after web deployment.

---

## Appendix A: Glossary

| Term | Definition |
| :--- | :--- |
| **Campus Feed** | Centralized feed reserved for official university, department, and organization announcements. |
| **Community Page (Page)** | User-created club, creative, or interest space with `Owner`, `Admin`, and `Member` roles and `Public`/`Private` visibility. |
| **Dummy Directory** | Seeded database table of fictional/test MSEUF student and employee numbers used to simulate registrar validation in the academic v1.0 release. |
| **Liquid Glass** | Translucent, glassmorphic UI styling used in UniCom's notification panel and overlays per the Figma prototype. |
| **MSEUF** | Manuel S. Enverga University Foundation, the target institution for UniCom. |
| **Officer Access** | Time-bound permission grant allowing a student to manage an official Organization's profile, announcements, and recruitment. |
| **OTP** | One-Time Password — a 6-digit numeric verification code emailed to a user's MSEUF Outlook address. |
| **Organization** | Officially recognized MSEUF university-wide or department-level student organization or council. |
| **RLS** | Row-Level Security — PostgreSQL authorization mechanism enforced per database row in Supabase. |
| **Social Feed** | General community feed where verified students and employees share posts, questions, and campus life updates. |
| **UniCom** | Working name for the University Community App. |

---

## Appendix B: Analysis Models

### B.1 Use Case Diagram

```mermaid
flowchart LR
    Student(["Student User"])
    Employee(["Employee User"])
    Officer(["Organization Officer"])
    PageOwner(["Page Owner / Admin"])
    Admin(["University Administrator"])

    subgraph UniCom["UniCom Platform"]
        UC1["Register & Verify via Email OTP"]
        UC2["View Campus & Social Feeds"]
        UC3["Create Post / Comment / React"]
        UC4["Publish Official Announcement"]
        UC5["Browse & Apply to Organizations"]
        UC6["Manage Org Profile & Applicants"]
        UC7["Create & Manage Community Page"]
        UC8["Create / Browse Marketplace & Rate"]
        UC9["Real-Time Messaging"]
        UC10["Global Search & Filter"]
        UC11["Report Content or User"]
        UC12["Admin Console: Moderate, Verify Orgs/Pages, Manage Users & Officer Access"]
    end

    Student --> UC1
    Student --> UC2
    Student --> UC3
    Student --> UC5
    Student --> UC7
    Student --> UC8
    Student --> UC9
    Student --> UC10
    Student --> UC11

    Employee --> UC1
    Employee --> UC2
    Employee --> UC3
    Employee --> UC4
    Employee --> UC8
    Employee --> UC9
    Employee --> UC10
    Employee --> UC11

    Officer --> UC4
    Officer --> UC6

    PageOwner --> UC7

    Admin --> UC4
    Admin --> UC12
```

### B.2 Entity-Relationship Diagram (ERD)

```mermaid
erDiagram
    UNIVERSITY_DIRECTORY {
        uuid id PK
        string id_number UK
        string full_name
        string email UK
        string role_type
        string department
        boolean is_active
    }

    USERS {
        uuid id PK
        string id_number FK
        string email UK
        string full_name
        string role
        string department
        string status
        float avg_rating
        timestamp created_at
    }

    ORGANIZATIONS {
        uuid id PK
        string org_code UK
        string name
        string short_name
        string handle UK
        string org_type
        string verification_status
        string page_status
        text mission
    }

    OFFICER_ACCESS {
        uuid id PK
        uuid user_id FK
        uuid org_id FK
        string position
        string status
        date expires_at
    }

    ORG_APPLICATIONS {
        uuid id PK
        uuid org_id FK
        uuid applicant_id FK
        string status
        timestamp submitted_at
    }

    PAGES {
        uuid id PK
        uuid owner_id FK
        string name
        string category
        string visibility
        string status
        text about
    }

    PAGE_MEMBERS {
        uuid id PK
        uuid page_id FK
        uuid user_id FK
        string role
        string invite_status
    }

    POSTS {
        uuid id PK
        uuid author_id FK
        uuid org_id FK
        uuid page_id FK
        string feed_type
        string visibility
        string urgency_tag
        text content
        jsonb media_urls
        timestamp created_at
    }

    COMMENTS_REACTIONS {
        uuid id PK
        uuid post_id FK
        uuid user_id FK
        string interaction_type
        text body
        timestamp created_at
    }

    MARKETPLACE_LISTINGS {
        uuid id PK
        uuid seller_id FK
        string title
        numeric price_php
        string category
        string transaction_type
        string condition
        string availability
        jsonb photo_urls
        timestamp created_at
    }

    TRANSACTION_RATINGS {
        uuid id PK
        uuid listing_id FK
        uuid rater_id FK
        uuid rated_user_id FK
        int score
        text review
        timestamp created_at
    }

    CONVERSATIONS {
        uuid id PK
        uuid listing_id FK
        timestamp created_at
    }

    MESSAGES {
        uuid id PK
        uuid conversation_id FK
        uuid sender_id FK
        text body
        boolean is_read
        timestamp sent_at
    }

    NOTIFICATIONS {
        uuid id PK
        uuid user_id FK
        string category
        string title
        text body
        boolean is_read
        timestamp created_at
    }

    REPORTS {
        uuid id PK
        string report_code UK
        uuid reporter_id FK
        string target_type
        uuid target_id
        string priority
        string status
        text reason
        timestamp created_at
    }

    AUDIT_LOGS {
        uuid id PK
        uuid admin_id FK
        string action
        string target_type
        uuid target_id
        text audit_reason
        timestamp created_at
    }

    UNIVERSITY_DIRECTORY ||--o| USERS : validates
    USERS ||--o{ POSTS : authors
    USERS ||--o{ COMMENTS_REACTIONS : creates
    POSTS ||--o{ COMMENTS_REACTIONS : receives
    ORGANIZATIONS ||--o{ OFFICER_ACCESS : grants
    USERS ||--o{ OFFICER_ACCESS : holds
    ORGANIZATIONS ||--o{ ORG_APPLICATIONS : receives
    USERS ||--o{ ORG_APPLICATIONS : submits
    ORGANIZATIONS ||--o{ POSTS : publishes
    USERS ||--o{ PAGES : owns
    PAGES ||--o{ PAGE_MEMBERS : has
    USERS ||--o{ PAGE_MEMBERS : joins
    PAGES ||--o{ POSTS : publishes
    USERS ||--o{ MARKETPLACE_LISTINGS : sells
    MARKETPLACE_LISTINGS ||--o{ TRANSACTION_RATINGS : rated_via
    MARKETPLACE_LISTINGS ||--o{ CONVERSATIONS : links
    CONVERSATIONS ||--o{ MESSAGES : contains
    USERS ||--o{ MESSAGES : sends
    USERS ||--o{ NOTIFICATIONS : receives
    USERS ||--o{ REPORTS : files
    USERS ||--o{ AUDIT_LOGS : performs
```

### B.3 Key Sequence Flows

#### Registration & Email OTP Verification Flow
```mermaid
sequenceDiagram
    actor User
    participant App as UniCom React App
    participant Auth as Supabase Auth / API
    participant Dir as Dummy Directory Table
    participant Mail as MSEUF Outlook Email

    User->>App: Select Student/Employee & submit form
    App->>Dir: Validate id_number & MSEUF email
    alt Not found or already registered
        Dir-->>App: Validation error
        App-->>User: Display error message
    else Valid directory record
        Dir-->>Auth: Match confirmed
        Auth->>Mail: Send 6-digit OTP (10 min expiry)
        App-->>User: Show Verify Email screen
        User->>App: Enter 6-digit OTP
        App->>Auth: Verify OTP
        alt Invalid or expired OTP
            Auth-->>App: Verification failed
            App-->>User: Prompt retry / Resend (60s cooldown)
        else Valid OTP
            Auth-->>App: Session JWT + Account Activated
            App-->>User: Show "Account Created!" -> Home Feed
        end
    end
```

#### Content Reporting & Admin Moderation Flow
```mermaid
sequenceDiagram
    actor Reporter as Verified User
    participant App as UniCom React App
    participant DB as Supabase PostgreSQL
    actor Admin as University Admin

    Reporter->>App: Report post / listing / user
    App->>DB: Insert row in REPORTS (status=open)
    DB-->>Admin: Realtime queue update in Admin Console
    Admin->>DB: Review report & submit action + audit_reason
    DB->>DB: Update target (remove/warn/ban) & mark report resolved
    DB->>DB: Append immutable entry to AUDIT_LOGS
    DB-->>Reporter: Push notification ("Your report has been reviewed")
```

---

## Appendix C: To Be Determined (TBD) and Follow-Up List

| ID | Item | Current Status | Owner / Next Action |
| :--- | :--- | :--- | :--- |
| **TBD-1** | Final Application Name | Using working title **UniCom** | Confirm with team and SE adviser before final defense. |
| **TBD-2** | Exact MSEUF Email Domain Pattern | Assumed `@student.mseuf.edu.ph` and `@mseuf.edu.ph` | Confirm official employee/student email domain patterns for Auth regex. |
| **TBD-3** | Figma UI for Marketplace Ratings & Reviews | Required in v1 (`FR-4.6.3.5`), not yet drawn in Figma `Highfed` | Add rating modal + seller rating summary to Figma `Highfed` Marketplace & Profile screens. |
| **TBD-4** | Production Hosting & Domain | Supabase free/pro tier + Vercel/Netlify candidate | Finalize deployment hosting before SE 2 rollout. |
| **TBD-5** | Post-v1 OCR Verification | Deferred from v1.0 | Revisit in SE 2 if registrar validation dataset or OCR budget is approved. |
