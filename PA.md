# PA: Product and Presentation

**Gatherly** aims to be a simple, collaborative, and accessible web platform for **managing** public and private **events**. It empowers users to easily **create**, **share**, and **participate** in events, while offering organizers intuitive tools to **manage participants and interactions**. The vision is to simplify event planning and foster meaningful connections.

## A9: Product

Gatherly redefines event organization by turning complex logistics into simple, collaborative experiences. Designed for everyone from casual hosts to professional organizers, our platform bridges the gap between planning and participating. With Gatherly, you don't just manage an event; you build a community. By combining intuitive management tools with social features like real-time voting and interactive discussions, we transform passive attendees into active participants. Gatherly eliminates the friction of coordination, empowering users to focus on what truly matters: creating unforgettable moments and fostering meaningful connections.


### 1. Installation

The source code for the Gatherly project is available on GitLab:
https://gitlab.up.pt/lbaw/lbaw2526/lbaw25101

To deploy the application using the production database, execute the following Docker command to pull and start the image from the group's GitLab Container Registry:

```docker run -d --name lbaw25101 -p 8000:80 gitlab.up.pt:5050/lbaw/lbaw2526/lbaw25101```

(The application will be accessible at http://localhost:8000)

### 2. Usage

#### 2.1. Administration Credentials

> Administration URL: http://localhost:8000/admin/users;  

| Username | Password |
| -------- | -------- |
| alice@gatherly.app    | password |

#### 2.2. User Credentials

| Type          | Username  | Password |
| ------------- | --------- | -------- |
| Event Organizer | bob@gatherly.app  | password |
| Regular User   | ricardo@example.com     | password |

#### 2.3. Mailtrap Credentials

| Email | Password |
| ----- | -------- |
| lbaw25101@gmail.com | FEUPLbaw25101. |

### 3. Application Help

We focused on Contextual Help to maintain a clean UI while providing guidance exactly where needed, supplemented by a dedicated FAQ area.

**Tooltips**: Implemented on icon-only buttons (e.g., "Vote", "Report", "Edit") to clarify their function without cluttering the interface.

Example: On the Event Details Page, hovering over the participants' avatars displays their full names, and hovering over the "Three dots" menu on comments reveals management options.

**Flash Messages**: Immediate feedback messages (Success/Error/Info) appear at the top of the page after key actions to confirm success or explain errors.

Example: Creating an event triggers "Evento criado com sucesso!", while trying to join a full event triggers "O evento está esgotado."

**FAQ Page**: A dedicated page allows users to learn more about the platform features and troubleshoot common issues.

Location: Accessible via the "FAQ" link in the footer.

### 4. Input Validation

We implemented a dual-layer validation strategy to ensure data integrity and user feedback.

**Client-Side Validation:**

Uses HTML5 constraints (required, type="email", min="0", maxlength="255") for immediate feedback.

Example: In the "Create Event" form, the date input prevents selecting past dates and the price input requires a numeric value.

**Server-Side Validation:**

Implemented via Laravel Validation within the Controller and Model logic. This ensures security even if client-side validation is bypassed.

Example: In EventController::store, we validate that end_date is after or equal to start_date and that the uploaded file is a valid image or gif.

### 5. Check Accessibility and Usability

To ensure that Gatherly provides an inclusive and intuitive experience for all users, we conducted rigorous testing based on industry-standard guidelines. The detailed results are documented in the following reports:

Accessibility: Evaluation based on the SAPO UX Accessibility Checklist, focusing on WCAG compliance to ensure the platform is perceivable and operable for everyone.

[Accessibility Report](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25101/-/blob/main/checklists/acessibilidade.pdf?ref_type=heads)

Usability: Evaluation based on the SAPO UX Usability Checklist, analyzing navigation efficiency, error prevention, and the overall user interface flow.

[Usability Report](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25101/-/blob/main/checklists/usabilidade.pdf?ref_type=heads)

### 6. HTML & CSS Validation

Technical validation was performed on the Event Page, which serves as the central hub of the product. This page was selected for validation as it integrates complex features such as comments, polls, and file sharing.

6.1. HTML Validation
We used the W3C Nu HTML Checker to validate the semantic structure and HTML5 compliance of our core page.

Target Page: Event Details Page (/events/{id})

[HTML Validation](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25101/-/blob/main/checklists/html.pdf?ref_type=heads)

Technical Note on Validation Errors: The minor validation errors identified in the report are a direct result of the Laravel @csrf blade directive. This directive is a mandatory security feature that protects the application against Cross-Site Request Forgery. It automatically generates a hidden <input> field within forms which, in some contexts, may be flagged by the W3C validator. These entries are essential for the application's security and do not represent actual structural or semantic flaws in the hand-written code.

6.2. CSS Validation
We used the W3C CSS Validator to ensure our stylesheets follow standard specifications, guaranteeing cross-browser compatibility and a responsive design.

Validated File: public/css/app.css

[CSS Validation](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25101/-/blob/main/checklists/css.pdf?ref_type=heads)

### 7. Revisions to the Project

Since the initial project specification, the scope has evolved to include more sophisticated features, requiring significant adjustments to our system design and data model. The key revisions include:

**Database Schema Evolution**: The original database creation script was **modified** to support new **complex features**. This involved **adding** new **tables** and **relationships** that were not initially foreseen, specifically to **handle** detailed **event tracking, polls, granular user permissions and other functionalities that emerged during the development process.**.

**Integration of External APIs**: To enhance the user experience, we integrated the **Google Maps API**. This allows users to **visualize event locations** on an interactive map directly within the Event Details page, a feature that required implementing **secure API key management** and **additional frontend logic** not originally planned.

**Task Scheduling & Automation**: We introduced **Laravel Scheduler** combined with **Unix Cron Jobs** within the Docker container. This allows the system to **automatically update event status** (e.g., from 'Scheduled' to 'Ongoing' or 'Finished') based on time, ensuring data consistency without manual intervention.

**Real-Time Capabilities**: The platform leverages WebSockets (**Pusher**) to power both the **notification system** and the **Event Group Chat**. This architecture **replaces** database **polling**, enabling **instant feedback** for critical actions and facilitating seamless, **real-time communication** among event attendees. This significantly **improves user experience, fosters community interaction, and engagement**.

### 8. Implementation Details

#### 8.1. Libraries Used

| Library/Framework | Description    | Usage Example |
| ------------- | ------- | ------ | 
| Laravel 11 | PHP Framework for backend logic. | Routing, Controllers, Eloquent ORM, Task Scheduling (cron jobs). |
| Bootstrap 5 | CSS Framework for responsive UI. | Grid system, Modals, Cards (Event Page). |
| Pusher | Real-time WebSocket service. | Sending notifications instantly. |
| Google Maps API | Mapping service. | Displaying event location on the Event Details page. |
| Bootstrap Icons | Icon library. | UI icons for buttons.|

#### 8.2 User Stories

| US Identifier | Name | Module | Priority | Team Members | State |
| ------------- | ---- | ------ | -------- | ------------ | ----- |
| US01 | See Home | Prototype | High | **João Pedro Marques Amaral Rosas de Sousa** | 100% |
| US02 | See about | Product | Medium | **Pedro Miguel Costa Marques** | 100% |
| US03 | Search | Prototype | High | **João Pedro Marques Amaral Rosas de Sousa** | 100% |
| US04 | Consult FAQ | Product | Medium | **Henrique Santana Vilarinho** | 100% |
| US05 | Consult Public Events | Prototype | High | **João Pedro Marques Amaral Rosas de Sousa** | 100% |
| US101 | Logout | Prototype | High | **João Pedro Marques Amaral Rosas de Sousa** | 100% |
| US102 | Recover Password | Product | Medium | **Henrique Santana Vilarinho** | 100% |
| US103 | Delete my Account | Product | Medium | **Gonçalo da Cruz Martins** | 100% |
| US104 | View Profile | Prototype | High | **João Pedro Marques Amaral Rosas de Sousa** | 100% |
| US105 | Edit Profile | Prototype | High | **João Pedro Marques Amaral Rosas de Sousa** | 100% |
| US106 | Upload Profile Picture | Product | Medium | **João Pedro Marques Amaral Rosas de Sousa** | 100% |
| US107 | Create Event | Prototype | High | **João Pedro Marques Amaral Rosas de Sousa** | 100% |
| US108 | Join Public Events | Prototype | High | **João Pedro Marques Amaral Rosas de Sousa** | 100% |
| US109 | Purchase Ticket to Paid Events | Inovation | Low | **João Pedro Marques Amaral Rosas de Sousa** | 100% |
| US110 | View Notifications | Product | Medium | **João Pedro Marques Amaral Rosas de Sousa** | 100% |
| US111 | Invite users to public events | Prototype | High | **João Pedro Marques Amaral Rosas de Sousa** | 100% |
| US201 | Register/Login | Prototype | High | **João Pedro Marques Amaral Rosas de Sousa** | 100% |
| US202 | Register/Login with Google account | Inovation | Low | **João Pedro Marques Amaral Rosas de Sousa** | 100% |
| US301 | Edit Event Details | Prototype | High | **João Pedro Marques Amaral Rosas de Sousa** | 100% |
| US302 | Add User to Event | Prototype | High | **João Pedro Marques Amaral Rosas de Sousa** | 100% |
| US303 | Manage Event Participants | Prototype | High | **Pedro Miguel Costa Marques** | 100% |
| US304 | Create Polls | Product | Medium | **Henrique Santana Vilarinho** | 100% |
| US305 | Cancel Event | Product | Medium | **Pedro Miguel Costa Marques** | 100% |
| US306 | Manage Event Visibility | Product | Medium | **Henrique Santana Vilarinho** | 100% |
| US401 | View Event Messages | Product | Medium | **Gonçalo da Cruz Martins** | 100% |
| US402 | Add Comments | Product | Medium | **Gonçalo da Cruz Martins** | 100% |
| US403 | Answer Polls | Product | Medium | **Henrique Santana Vilarinho** | 100% |
| US404 | Upload Files | Product | Medium | **João Pedro Marques Amaral Rosas de Sousa** | 100% |
| US405 | Vote in Comments | Product | Medium | **Pedro Miguel Costa Marques** | 100% |
| US406 | View Attendees List | Product | Medium | **João Pedro Marques Amaral Rosas de Sousa** | 100% |
| US407 | Leave Event | Product | Medium | **Henrique Santana Vilarinho** | 100% |
| US408 | Edit and Delete Comments | Product | Medium | **Gonçalo da Cruz Martins** | 100% |
| US501 | Browse Events | Product | Medium | **João Pedro Marques Amaral Rosas de Sousa** | 100% |
| US502 | View Event Details | Product | Medium | **João Pedro Marques Amaral Rosas de Sousa** | 100% |
| US503 | Manage Event Reports | Product | Medium | **Gonçalo da Cruz Martins** | 100% |
| US504 | Delete Event | Product | Medium | **João Pedro Marques Amaral Rosas de Sousa** | 100% |
| US505 | Administer User Accounts | Prototype | High | **João Pedro Marques Amaral Rosas de Sousa** | 100% |
| US506 | Comment report | Product | Medium | **Gonçalo da Cruz Martins** | 100% |
| US507 | Comment report analysis | Product | Medium | **Gonçalo da Cruz Martins** | 100% |
| US508 | Google Maps API integration | Inovation | Low | **João Pedro Marques Amaral Rosas de Sousa** | 100% |
| US509 | Main Features | Product | Medium | **João Pedro Marques Amaral Rosas de Sousa** | 100% |
| US510 | Receive Event Update Notification | Product | Medium | **João Pedro Marques Amaral Rosas de Sousa** | 100% |
| US511 | Receive Invitation Notification | Product | Medium | **João Pedro Marques Amaral Rosas de Sousa** | 100% |
| US512 | Report Events | Prototype | High | **João Pedro Marques Amaral Rosas de Sousa** | 100% |
| US513 | Search Reports | Product | Medium | **Gonçalo da Cruz Martins** | 100% |


---


## A10: Presentation

### 1. Product presentation

Gatherly is a collaborative web platform designed to simplify the organization and management of events for individuals and communities. It empowers users to seamlessly create, share, and join both public and private events, ranging from casual meetups to structured gatherings. The system emphasizes usability and social interaction, allowing authenticated users to manage their own schedules, invite others, and maintain a personal profile with a reputation system.

The platform distinguishes itself through robust interactive features, including real-time notifications and event group chats powered by WebSockets. Key functionalities include advanced search and filtering for discovery, interactive polls for decision-making within events, file sharing, and a comprehensive commenting system. Furthermore, the system includes Google Maps integration for location visualization and a dedicated administration dashboard for managing users and handling content reports.

### 2. Video presentation

The video file (lbaw25101.mp4) will be available on Moodle until the submission deadline on 31/12.

---

## Revision history

Changes made to the first submission:
1. Item 1
1. ..

***
GROUP25101, 15/12/2025

* Pedro Marques, up202306326@up.pt
* João Sousa, up202304607@up.pt
* Gonçalo Martins, up202306967@up.pt
* Henrique Vilarinho, up202307037@up.pt (Editor)