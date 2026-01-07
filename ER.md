# ER: Requirements Specification Component

**Gatherly** aims to be a simple, collaborative, and accessible web platform for **managing** public and private **events**. It empowers users to easily **create**, **share**, and **participate** in events, while offering organizers intuitive tools to **manage participants and interactions**. The vision is to simplify event planning and foster meaningful connections.

## A1: Gatherly

The **Gatherly** system is being developed by a team of students from FEUP, within the scope of the LBAW course, as a product aimed at users who wish to collaboratively organize events in both private and public settings.

The main goal of the project is the development of a **web-based information system** for **organizing**, **sharing**, and **attending events**. This is a tool that can be used by single individuals, communities, groups of friends, families, companies, or other organizations.

The application allows users to **create and manage events**, **send and respond to invitations**, and **interact** through **comments**, **polls**, and **file sharing**. **Events** can be either **public**, visible to anyone, or **private**, accessible only to invited users. The system provides **search and filtering options**, allowing users to easily find events by **date, location, category, or organizer**. The system ensures smooth participation management, **including joining, leaving, or purchasing tickets for events**.

Users are divided into **roles** with distinct privileges:

**-Administrators** oversee the system and manage reports; **Visitors** have access only to viewing public event information and are able to sign up/login;

\-**Authenticated Users** create events and manage their own participation in other events.

\-When an authenticated user creates an event; they become its **Owner**, which grants them full management control over that event;

\-Authenticated users who join or are invited to an event become its **Attendees**, allowing them to participate, comment, and interact within the event.

The platform will feature an **adaptive design**, ensuring a consistent, high-quality browsing experience across all platforms. It emphasizes **easy navigation**, a **clear interface**, and **reliable collaboration tools**.

---











## A2: Actors and User stories

This artifact details the actors and user stories, documenting the project’s requirements in an agile way.

### 1. Actors

<div align="center">

<img width="676" height="561" alt="image" src="https://github.com/user-attachments/assets/ab2b3be7-28b6-4be9-9f2b-8ce3566ff8a0" />

<br>

<i>Figure 1: Gatherly Actors.</i>

</div>


| Identifier | Description |
|------------|-------------|
| User | Generic user with access to public information. |
| Authenticated User | User with an account who can access both public and restricted information. |
| Visitor | Unauthenticated user who can register (sign up) or sign in to the system. |
| Owner | Authenticated user who creates and manages events, with full control over their details and participants. |
| Attendee | Authenticated user who joins or is invited to an event, allowing them to participate, comment, and interact within that event. |
| Administrator | Responsible for managing users and handling moderation tasks. |
| OAuth API | External OAuth API used to register or authenticate into the system. |
| Calendar API | External API used to manage and synchronize calendar events. |

<div align = "center"><i> Table 1 : Gatherly actors description. </i></div>

### 2. User Stories

For the Gatherly system, consider the user stories that are presented in the following sections.


#### 2.1. User

| Identifier | Name | Priority | Responsible | Description |
|------------|------|----------|-------------|-------------|
| US01 | See Home | Prototype | Pedro Marques | As a user, I want to access the home page, so that I can see the public events. |
| US02 | See about (FR.061)  | Product | João Sousa | As a user, I want to access the about page, so that I can see a description of the website and its creators. |
| US03 | Search (FR.104) | Prototype | Gonçalo Martins | As a user, I want to search using keywords, so that I can quickly find the event  I'm specifically looking for. |
| US04 | Consult FAQ (FR.0.62) | Product | Henrique Vilarinho | As a user, I want to access the FAQs, so that I can get quick answers to common questions. |
| US05 | Consult Public Events (FR.101,102) | Prototype | João Sousa | As a user, I want to browse and see information about public events, so that I can discover events of interest without needing to participate or be invited. |

<div align = "center"><i> Table 2 : User user stories. </i></div>

#### 2.2. Authenticated User

| Identifier | Name | Priority | Responsible | Description |
|------------|------|----------|-------------|-------------|
| US101 | Logout (FR.011) | Prototype | Henrique Vilarinho | As an authenticated user, I want to Log out, so that I can securely end my session when I am done. |
| US102 | Recover Password (FR.013) | Product | João Sousa | As an authenticated user, I want to recover my password, so that I can regain access to my account if I forget it. |
| US103 | Delete my Account (FR.014) | Product | Gonçalo Martins | As an authenticated user, I want to delete my account, so that I can permanently remove my personal data and stop using the platform. |
| US104 | View Profile (FR.021) | Prototype | Pedro Marques | As an authenticated user, I want to visit and view other users’ profiles, so that I can see their information and events. |
| US105 | Edit Profile (FR.022) | Prototype | João Sousa | As an authenticated user, I want to edit my profile, so that I can update my personal information and keep my account details accurate and up to date. |
| US106 | Upload Profile Picture (FR.023) | Product | Henrique Vilarinho | As an authenticated user, I want to upload a profile picture, so that I can personalize my account and make it easier for others to recognize me. |
| US107 | Create Event (FR.201) | Prototype | Gonçalo Martins | As an authenticated user, I want to create a new event by providing details such as title, description, date, time, location, and category, so that I can organize activities and invite other users to participate. |
| US108 | Join Public Events (FR.205) | Prototype | João Sousa | As an authenticated user, I want to join a public event, so that I can participate in activities open to all users and have my attendance registered in the system. |
| US109 | Purchase Ticket to Paid Events (FR.211) | Inovation | Henrique Vilarinho | As an authenticated user, I want to purchase a ticket for a paid event by selecting a payment method and confirming the transaction, so that I can secure my participation and gain access to the event. |
| US110 | View a list of notifications, be able to tag them as read (FR.071,072) | Product | João Sousa | As an authenticated user, I want to view my list of notifications and be able to mark them as read, so that I can keep track of my notifications and handle them efficiently. |
| US111 | Invite users to public events (FR.202) | Prototype | Pedro Marques | As an authenticated user, I want to be able to invite other users to public events, so that I can help others discover and participate in events even if I did not create them. |
| US112 | Report Events | Prototype | João Sousa | As an authenticated user, I want to be able to report public events. |
| US113 | Receive Invitation Notification | Prototype | João Sousa | As an authenticated user, I want to receive a notification when I am invited to an event, so that I can be aware of the invitation and respond quickly. |
| US114 | Receive Event Update Notification | Product | Pedro Marques | As an authenticated user, I want to receive a notification when an event I am attending is updated (e.g., change of date or location), so that I can adjust my plans accordingly. |
| US115 | Export to Calendar | Innovation | João Sousa | As an authenticated user, I want to export the events I am attending to an external calendar (e.g., Google Calendar) using a Calendar API, so that I can centralize and manage my schedule efficiently. |




<div align = "center"><i> Table 3 : Authenticated User user stories. </i></div>

#### 2.3. Visitor

| Identifier | Name | Priority | Responsible | Description |
|------------|------|----------|-------------|-------------|
| US201 | Register/Login (FR.011,012) | Prototype | Pedro Marques | As a Visitor, I want to be able to sign up and log in, so that I can create an account and securely access my account. |

<div align = "center"><i> Table 4 : Visitor user stories. </i></div>

#### 2.4. Owner

| Identifier | Name | Priority | Responsible | Description |
|------------|------|----------|-------------|-------------|
| US301 | Edit Event Details (FR.501) | Prototype | Pedro Marques | As an Owner, I want to be able to manage my created events (create, edit, and delete them), so that I can keep the event information accurate, up to date, and under my control. |
| US302 | Add User to Event (FR.502) | Prototype | João Sousa | As an Owner, I want to be able to add users to my event, so that I can ensure the right participants are included and have access to the event details. |
| US303 | Manage Event Participants (FR.503) | Prototype | Gonçalo Martins | As an Owner, I want to be able to manage participants of my events, so that I can remove or approve users, and keep the event participation organized and accurate. |
| US304 | Create Polls (FR.504) | Product | Henrique Vilarinho | As an Owner, I want to be able to create polls for my events, so that I can gather feedback or votes from participants and make decisions based on their input. |
| US305 | Cancel Event (FR.505) | Product | Pedro Marques | As an Owner, I want to be able to cancel my event, so that I can alert participants and prevent further registrations or attendance. |
| US306 | Manage Event Visibility (FR.506) | Product | João Sousa | As an Owner, I want to be able to manage the visibility of my events, so that I can control who can see or join them and ensure privacy or exclusivity as needed. |

<div align = "center"><i> Table 5 : Owner user stories. </i></div>

#### 2.5. Attendee

| Identifier | Name | Priority | Responsible | Description |
|------------|------|----------|-------------|-------------|
| US401 | View Event Messages (FR.301) | Product | Pedro Marques | As an attendee, I want to view event messages, so that I can stay updated about the event. |
| US402 | Add Comments (FR.302) | Product | Gonçalo Martins | As an attendee, I want to be able to add comments, so that I communicate with the other ateendees of the event. |
| US403 | Answer Polls (FR.303) | Product | Henrique Vilarinho | As an attendee, I want to be able to answer polls, so that I can share my opinion and participate in event decisions or feedback. |
| US404 | Upload Files (FR.304) | Product | João Sousa | As an attendee, I want to be able to upload files, so that I can share resources and contribute to the event. |
| US405 | Vote in Comments (FR.305) | Product | Pedro Marques | As an attendee, I want to be able to vote in comments, so that I can express agreement or support for other attendees’ contributions. |
| US406 | View Attendees List (FR.306) | Product | Gonçalo Martins | As an attendee, I want to view attendees list, so that I can know who is participating in the event. |
| US407 | Leave Event (FR.307) | Product | Henrique Vilarinho | As an attendee, I want to be able to leave an event, so that I can stop participating in it. |
| US408 | Edit and Delete Comments | Product | Gonçalo Martins | As an attendee, I want to be able to edit and delete my comments, so that I can correct mistakes, update information, or remove content I no longer want to share. |

<div align = "center"><i> Table 6 : Attendee user stories. </i></div>

#### 2.6. Administrator

| Identifier | Name | Priority | Responsible | Description |
|------------|------|----------|-------------|-------------|
| US501 | Browse Events (FR.701) | Product | Pedro Marques | As an Administrator, I want to be able to browse all events, so that I can view their details, monitor activity, and oversee the platform efficiently. |
| US502 | View Event Details (FR.702) | Product | João Sousa | As an Administrator, I want to be able to view detailed information of any event, so that I can monitor its status, participants, and associated data for management and oversight purposes. |
| US503 | Manage Event Statistics (FR.703) | Product| Gonçalo Martins | As an Administrator, I want to be able to manage event reports, so that I can review statistics, track issues, and ensure proper oversight of all events on the platform. |
| US504 | Delete Event (FR.704) | Product | Gonçalo Martins | As an Administrator, I want to be able to delete any event, so that I can remove inappropriate or obsolete events and maintain the integrity of the platform. |
| US505 | Administer User Accounts (FR.042, 043) | Prototype | Henrique Vilarinho | As an Administrator, I want to search, view, edit, block, unblock and create user accounts, so that I can manage users efficiently. |

<div align="center"><i> Table 7 : Administrator user stories. </i></div>

### 3. Supplementary Requirements

This section outlines the business rules, technical specifications, and other non-functional requirements of the project.

#### 3.1. Business rules

A business rule specifies or limits a particular aspect of a business, aiming to establish its structure or guide its behavior. Business rules often serve as a complement to functional or user interface requirements.

| Identifier | Name | Description |
|------------|------|-------------|
| BR01 | Event Ownership | Only the creator of an event (Owner) or an Administrator can edit or delete that event. |
| BR02 | Event Capacity | The number of participants for an event cannot exceed the maximum capacity defined by the Owner. |
| BR03 | Event Cancellation | When an event is cancelled, all registered participants must be alerted, and no further registrations are allowed. |
| BR04 | Poll Participation | Only participants registered for an event can vote in polls associated with that event. |
| BR05 | Event Visibility | The visibility of events (public or private) must be enforced based on Owner settings and user permissions. |
| BR06 | Event Reports | Administrators can access event reports for any event, while Owners can only access reports for events they created. |
| BR07 | Account Deletion | When a user deletes their account, all events they created must remain accessible for reporting purposes, with ownership reassigned if necessary. |
| BR08 | Constraints with Dates | All the dates are validated to ensure they are valid. All time periods must be validated to ensure that the exit date is greater than or equal to the entry date.|
| BR09 | Event Self Commenting | A user cannot write comments to their own event, but they can answer others’ comments. While it is discouraged that event owners add extra information or do self-promotion in the comment section, they are encouraged to engage with attendees through responses. |

<div align="center"><i> Table 8 : Gatherly business rules. </i></div>

#### 3.2. Technical requirements

Technical requirements define the essential technical characteristics that the system must comply with to function effectively. They provide a foundation for the system’s architecture and guide implementation decisions, ensuring that the application remains stable, responsive, and adaptable.

| Identifier | Name | Description |
|------------|------|-------------|
| TR01 | **Performance** | The system should have response times shorter than 2s to ensure the user's attention. **The system will be accessed by users who expect fast and seamless interaction. Long delays may lead to frustration and abandonment of the system.** |
| TR02 | **Robustness** | The system must be prepared to handle and continue operating when runtime errors occur. **The system may be used in different environments and by users with varying technical skills. Unexpected conditions such as invalid inputs or unavailable resources must not cause the system to crash.** |
| TR03 | Scalability | The system must be prepared to deal with the growth in the number of users and their actions. |
| TR04 | **Security** | The system must store user passwords securely. **It’s important for the system to be safe in order to protect sensitive user information, prevent unauthorized access, and maintain user trust.** |
| TR05 | Availability | The system must be available 99% of the time in each 24-hour period. |

<div align="center"><i> Table 9 : Gatherly Technical Requirements. </i></div>

#### 3.3. Restrictions

Restrictions are the limits we have to work within when building the system.

| Identifier | Name | Description |
|------------|------|-------------|
| C01 | Deadline | The system must be ready to use by the end of the current semester. |
| C02 | Security | Passwords must be stored using secure hashing, ensuring a basic level of protection. |

<div align="center"><i> Table 10: Gatherly project restrictions. </i></div>

---

## A3: Information Architecture

### 1. Sitemap

A sitemap is a visual overview that illustrates how the different pages of a website are connected and how the information is structured. It lists all the planned pages and offers a broad perspective on the organization of the site’s content.

The Gatherly system is organized in four main areas, the **Static Pages** that provide general information about the system, the **Events Pages** used to explore and access the events collection, the **User Pages** and the **Admin Pages**, with administration features.

![SiteMap.drawio__4_](uploads/42c07f5839f0318bdd6a5486e9f23433/SiteMap.drawio__4_.png)

<div align="center"><i> Figure 2 : Gatherly Sitemap. </i></div>

### 2. Wireframes

Wireframes are used to represent layout concepts, content, and the overall structure of a page. A wireframe shows how space is distributed, how elements are prioritized, and which features are included.

For the Gatherly system, the wireframes for the Home Page and the Event Details are presented in Figures 3 and 4, respectively.

#### UI01: Home Page


![image](uploads/a3251aa43b5cbcde594340d811ecd59a/image.png){width=1218 height=684}

<div align="center"><i> Figure 3: Gatherly Home Page Wireframe. </i></div>

#### UI12: Event Details


![image](uploads/6b74aa439c5b8f1d14e34560a988d8a5/image.png){width=1011 height=702}

<div align="center"><i> Figure 4: Gatherly Event Details Page Wireframe. </i></div>

---

## Revision history

Changes made to the first submission:

1. Item 1
2. ...

---

GROUP25101, 29/09/2025

* Pedro Marques, up202306326@up.pt (Editor)
* João Sousa, up202304607@up.pt
* Gonçalo Martins, up202306967@up.pt
* Henrique Vilarinho, up202307037@up.pt