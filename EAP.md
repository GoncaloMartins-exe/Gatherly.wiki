# EAP: Architecture Specification and Prototype

**Gatherly** aims to be a simple, collaborative, and accessible web platform for **managing** public and private **events**. It empowers users to easily **create**, **share**, and **participate** in events, while offering organizers intuitive tools to **manage participants and interactions**. The vision is to simplify event planning and foster meaningful connections.

## A7: Web Resources Specification

This artifact defines how Gatherly’s data and functionalities are exposed through web services. It specifies the OPEN API structure, endpoints, and communication standards connecting the frontend and backend. The goal is to ensure a secure, consistent, and modular development that allows users to create, manage, and participate in events while maintaining data integrity and performance.

### 1. Overview

This section outlines the Gatherly web application structure by defining its main modules. Detailed specifications for the web resources included in the vertical prototype can be found in the individual OpenAPI documentation of each module.


| Module | Description |
|---------------|------------------|
| **M01** : Authentication and Individual Profile | Web resources associated with user authentication and individual profile management. Includes the following system features: login/logout, registration, view and edit personal profile information, and upload profile picture. |
| **M02** : Events| Web resources associated within events. Includes the following system features: create events, view public event details, edit events, delete events, and search events. |
| **M03** : Participation and Social | Web resources associated with user interaction within events. Includes the following system features: send/accept/reject invitations, join/leave public events, add/edit/erase comments, and create and vote on polls. |
| **M04** : Administration | Web resources associated with platform administration. Includes the following system features: dashboard, manage users (search, create, block, delete). |


### 2. Permissions

This section defines the permissions used in the modules to establish the conditions of access to resources.

| Permission | Name | Description |
|---------------|------------------|---------------|
| PUB | Public | Users without any privileges (Visitors). |
| USR | User | Authenticated users (can create events, join events, comment, vote). |
| OWN | Owner | Users who are owners of the specific information (e.g., own profile, creator of an event). |
| ADM | Administrator | Gatherly system administrators (can manage users, reports and content). |

### 3. OpenAPI Specification

This section includes the complete API specification in OpenAPI (YAML) for the vertical prototype (A8).

Link to the OpenAPI file : [`a7_openapi.yaml`](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25101/-/blob/main/a7_openapi.yaml) file in the group's repository.


```
openapi: 3.0.0

info:
  version: '1.0'
  title: 'Gatherly Web API'
  description: 'Web Resources Specification (A7) for Gatherly'

servers:
  - url: http://lbaw.fe.up.pt
    description: Production server
  - url: http://localhost:8000
    description: Local development server

tags:
  - name: 'M01: Authentication and Individual Profile'
  - name: 'M02: Events'
  - name: 'M03: Participation and Social'
  - name: 'M04: Administration'

paths:
  # --- M01: AUTHENTICATION & PROFILE ---
  /login:
    get:
      operationId: R101
      summary: 'R101: Show Login Form'
      tags:
        - 'M01: Authentication and Individual Profile'
      responses:
        '200':
          description: 'Ok. Show Login UI'
    post:
      operationId: R102
      summary: 'R102: Process Login'
      tags:
        - 'M01: Authentication and Individual Profile'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                email:
                  type: string
                  format: email
                password:
                  type: string
                  format: password
              required:
                - email
                - password
      responses:
        '302':
          description: 'Redirect to home or intended page.'

  /logout:
    post:
      operationId: R103
      summary: 'R103: Logout User'
      tags:
        - 'M01: Authentication and Individual Profile'
      responses:
        '302':
          description: 'Redirect to login page.'

  /register:
    get:
      operationId: R104
      summary: 'R104: Show Register Form'
      tags:
        - 'M01: Authentication and Individual Profile'
      responses:
        '200':
          description: 'Ok. Show Register UI'
    post:
      operationId: R105
      summary: 'R105: Register New User'
      tags:
        - 'M01: Authentication and Individual Profile'
      requestBody:
        required: true
        content:
          multipart/form-data:
            schema:
              type: object
              properties:
                name:
                  type: string
                email:
                  type: string
                  format: email
                password:
                  type: string
                  format: password
                password_confirmation:
                  type: string
                  format: password
                profile_picture:
                  type: string
                  format: binary
              required:
                - name
                - email
                - password
      responses:
        '302':
          description: 'Redirect to home page.'

  /profile:
    get:
      operationId: R106
      summary: 'R106: View My Profile'
      tags:
        - 'M01: Authentication and Individual Profile'
      responses:
        '200':
          description: 'Ok. Show Profile UI'
    patch:
      operationId: R107
      summary: 'R107: Update Profile'
      tags:
        - 'M01: Authentication and Individual Profile'
      requestBody:
        content:
          multipart/form-data:
            schema:
              type: object
              properties:
                name:
                  type: string
                bio:
                  type: string
                profile_picture:
                  type: string
                  format: binary
      responses:
        '302':
          description: 'Redirect to profile view.'
    delete:
      operationId: R108
      summary: 'R108: Delete Account'
      tags:
        - 'M01: Authentication and Individual Profile'
      responses:
        '302':
          description: 'Redirect to home page.'

  /profile/edit:
    get:
      operationId: R109
      summary: 'R109: Show Edit Profile Form'
      tags:
        - 'M01: Authentication and Individual Profile'
      responses:
        '200':
          description: 'Ok. Show Edit Profile UI'

  /profile/delete-account:
    get:
      operationId: R110
      summary: 'R110: Show Delete Account Confirmation'
      tags:
        - 'M01: Authentication and Individual Profile'
      responses:
        '200':
          description: 'Ok. Show Delete Confirmation UI'

  /users/{id}:
    get:
      operationId: R111
      summary: 'R111 : View Public Profile'
      description: 'View the profile of another user. Access: USR'
      tags:
        - 'M01: Authentication and Individual Profile'
      parameters:
        - in: path
          name: id
          required: true
          schema:
            type: integer
          description: ID of the user to view
      responses:
        '200':
          description: 'Ok. Show Public Profile UI'

  # --- M02: EVENTS ---
  /events/{id}:
    get:
      operationId: R201
      summary: 'R201: View Event Details'
      tags:
        - 'M02: Events'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        '200':
          description: 'Ok. Show Event Details UI'
    put:
      operationId: R202
      summary: 'R202: Update Event'
      tags:
        - 'M02: Events'
      parameters:
        - in: path
          name: id
          required: true
      requestBody:
        content:
          application/x-www-form-urlencoded:
            schema:
              $ref: '#/components/schemas/EventInput'
      responses:
        '302':
          description: 'Redirect to event details.'
    delete:
      operationId: R203
      summary: 'R203: Delete Event'
      tags:
        - 'M02: Events'
      parameters:
        - in: path
          name: id
          required: true
      responses:
        '302':
          description: 'Redirect to home.'

  /events:
    get:
      operationId: R204
      summary: 'R204: List All Events'
      tags:
        - 'M02: Events'
      responses:
        '200':
          description: 'Ok. Show Events List UI'
    post:
      operationId: R205
      summary: 'R205: Create Event'
      tags:
        - 'M02: Events'
      requestBody:
        content:
          application/x-www-form-urlencoded:
            schema:
              $ref: '#/components/schemas/EventInput'
      responses:
        '302':
          description: 'Redirect to event details.'

  /events/create:
    get:
      operationId: R206
      summary: 'R206: Show Create Event Form'
      tags:
        - 'M02: Events'
      responses:
        '200':
          description: 'Ok. Show Create Event UI'

  /events/{id}/edit:
    get:
      operationId: R207
      summary: 'R207: Show Edit Event Form'
      tags:
        - 'M02: Events'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        '200':
          description: 'Ok. Show Edit UI'

  /api/search:
    get:
      operationId: R208
      summary: 'R208: Search Events (AJAX)'
      tags:
        - 'M02: Events'
      parameters:
        - in: query
          name: query
          schema:
            type: string
          required: true
      responses:
        '200':
          description: 'JSON list of events'
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/EventSummary'
  
  /my-events:
    get:
      operationId: R209
      summary: 'R209: View My Events'
      tags:
        - 'M02: Events'
      responses:
        '200':
          description: 'Ok. Show My Events UI (Tabs)'

  # --- M03: PARTICIPATION AND SOCIAL ---
  /events/{id}/join:
    post:
      operationId: R301
      summary: 'R301: Join Event'
      tags:
        - 'M03: Participation and Social'
      parameters:
        - in: path
          name: id
          required: true
      responses:
        '302':
          description: 'Redirect back.'

  /events/{id}/leave:
    delete:
      operationId: R302
      summary: 'R302: Leave Event'
      tags:
        - 'M03: Participation and Social'
      parameters:
        - in: path
          name: id
          required: true
      responses:
        '302':
          description: 'Redirect back.'

  /events/{id}/add-user:
    post:
      operationId: R303
      summary: 'R303: Add User to Event (Owner)'
      tags:
        - 'M03: Participation and Social'
      parameters:
        - in: path
          name: id
          required: true
      requestBody:
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                email:
                  type: string
                  format: email
      responses:
        '302':
          description: 'Redirect back.'

  /events/{id}/invite:
    post:
      operationId: R304
      summary: 'R304: Invite User to Event'
      tags:
        - 'M03: Participation and Social'
      parameters:
        - in: path
          name: id
          required: true
      requestBody:
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                email:
                  type: string
                  format: email
      responses:
        '302':
          description: 'Redirect back.'

  /events/{event}/attendee/{user}:
    delete:
      operationId: R305
      summary: 'R305: Remove Attendee (Kick)'
      description: 'Owner removes a participant from the event.'
      tags:
        - 'M03: Participation and Social'
      parameters:
        - in: path
          name: event
          required: true
          schema:
            type: integer
        - in: path
          name: user
          required: true
          schema:
            type: integer
      responses:
        '200':
          description: 'JSON success (if AJAX)'
        '302':
          description: 'Redirect back (if standard request)'

  /events/{event}/attendee/{user}/accept:
    patch:
      operationId: R306
      summary: 'R306: Accept Attendee Request'
      tags:
        - 'M03: Participation and Social'
      parameters:
        - in: path
          name: event
          required: true
        - in: path
          name: user
          required: true
      responses:
        '200':
          description: 'JSON success'
        '302':
          description: 'Redirect back'

  /events/{event}/attendee/{user}/reject:
    delete:
      operationId: R307
      summary: 'R307: Reject Attendee Request'
      tags:
        - 'M03: Participation and Social'
      parameters:
        - in: path
          name: event
          required: true
        - in: path
          name: user
          required: true
      responses:
        '200':
          description: 'JSON success'
        '302':
          description: 'Redirect back'

  /invites/{invite}/accept:
    post:
      operationId: R308
      summary: 'R308: Accept Invitation'
      tags:
        - 'M03: Participation and Social'
      parameters:
        - in: path
          name: invite
          required: true
          description: ID of the invitation
      responses:
        '302':
          description: 'Redirect back.'

  /invites/{invite}/decline:
    delete:
      operationId: R309
      summary: 'R309: Decline Invitation'
      tags:
        - 'M03: Participation and Social'
      parameters:
        - in: path
          name: invite
          required: true
          description: ID of the invitation
      responses:
        '302':
          description: 'Redirect back.'

  /events/{id}/comments:
    post:
      operationId: R310
      summary: 'R310: Add Comment'
      tags:
        - 'M03: Participation and Social'
      parameters:
        - in: path
          name: id
          required: true
          schema:
            type: integer
      requestBody:
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                content:
                  type: string
      responses:
        '302':
          description: 'Redirect back.'

  /events/{event}/comments/{comment}:
    put:
      operationId: R311
      summary: 'R311: Update Comment'
      tags:
        - 'M03: Participation and Social'
      parameters:
        - in: path
          name: event
          required: true
        - in: path
          name: comment
          required: true
      requestBody:
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                content:
                  type: string
      responses:
        '302':
          description: 'Redirect back.'
    delete:
      operationId: R312
      summary: 'R312: Delete Comment'
      tags:
        - 'M03: Participation and Social'
      parameters:
        - in: path
          name: event
          required: true
        - in: path
          name: comment
          required: true
      responses:
        '302':
          description: 'Redirect back.'

  /events/{id}/poll:
    post:
      operationId: R313
      summary: 'R313: Create Poll'
      tags:
        - 'M03: Participation and Social'
      parameters:
        - in: path
          name: id
          required: true
          schema:
            type: integer
      requestBody:
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                content:
                  type: string
                options:
                  type: array
                  items:
                    type: string
      responses:
        '302':
          description: 'Redirect back.'
  /polls/{id}/vote:
    post:
      operationId: R314
      summary: 'R314: Vote in Poll'
      description: 'Submit a vote for a specific poll option. Access: Confirmed Attendee'
      tags:
        - 'M03: Participation and Social'
      parameters:
        - in: path
          name: id
          required: true
          schema:
            type: integer
          description: ID of the poll
      requestBody:
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                option_id:
                  type: integer
                  description: ID of the selected option
      responses:
        '302':
          description: 'Redirect back with success message.'

  /polls/{id}/close:
    patch:
      operationId: R315
      summary: 'R315: Close Poll'
      description: 'Close a poll to prevent further voting. Access: OWN, ADM'
      tags:
        - 'M03: Participation and Social'
      parameters:
        - in: path
          name: id
          required: true
          schema:
            type: integer
          description: ID of the poll
      responses:
        '302':
          description: 'Redirect back with success message.'

  /polls/{id}:
    delete:
      operationId: R316
      summary: 'R316: Delete Poll'
      description: 'Permanently remove a poll. Access: OWN, ADM'
      tags:
        - 'M03: Participation and Social'
      parameters:
        - in: path
          name: id
          required: true
          schema:
            type: integer
          description: ID of the poll
      responses:
        '302':
          description: 'Redirect back with success message.'

  /events/{id}/report:
    post:
      operationId: R317
      summary: 'R317: Report Event'
      tags:
        - 'M03: Participation and Social'
      parameters:
        - in: path
          name: id
          required: true
          schema:
            type: integer
      requestBody:
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                reason:
                  type: string
                  enum: [spam, fraud, inappropriate, misleading, other]
                details:
                  type: string
      responses:
        '302':
          description: 'Redirect back with success message.'

  # --- M04: ADMINISTRATION ---
  /admin/users:
    get:
      operationId: R401
      summary: ' R401: List Users'
      tags:
        - 'M04: Administration'
      parameters:
        - in: query
          name: query
          schema:
            type: string
          description: Search term
      responses:
        '200':
          description: 'Ok. Show Admin Users Table'
    post:
      operationId: R402
      summary: 'R402: Create User (Admin)'
      tags:
        - 'M04: Administration'
      requestBody:
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name: 
                  type: string
                email: 
                  type: string
                password: 
                  type: string
                is_admin:
                  type: boolean
      responses:
        '302':
          description: 'Redirect to user list.'

  /admin/users/create:
    get:
      operationId: R403
      summary: 'R403: Show Create User Form'
      tags:
        - 'M04: Administration'
      responses:
        '200':
          description: 'Ok. Show Create User UI'

  /admin/users/{user}/block:
    patch:
      operationId: R404
      summary: 'R404: Block/Unblock User'
      tags:
        - 'M04: Administration'
      parameters:
        - in: path
          name: user
          required: true
          description: User ID
      responses:
        '302':
          description: 'Redirect back with success message.'

  /admin/users/{user}:
    delete:
      operationId: R405
      summary: 'R405: Delete User'
      tags:
        - 'M04: Administration'
      parameters:
        - in: path
          name: user
          required: true
      responses:
        '302':
          description: 'Redirect back with success message.'

  /reports/{report}/status:
    patch:
      operationId: R406
      summary: 'R406: Update Report Status'
      description: 'R406: Change the status of a report'
      tags:
        - 'M04: Administration'
      parameters:
        - in: path
          name: report
          required: true
          schema:
            type: integer
          description: ID of the report
      requestBody:
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                status:
                  type: string
                  enum: [pending, resolved, rejected]
      responses:
        '302':
          description: 'Redirect back with success message.'
components:
  schemas:
    EventInput:
      type: object
      properties:
        title:
          type: string
        description:
          type: string
        start_date:
          type: string
          format: date-time
        end_date:
          type: string
          format: date-time
        location:
          type: string
        visibility:
          type: string
          enum: [public, private]
        capacity:
          type: integer
        price:
          type: number
      required:
        - title
        - start_date
        - location
    EventSummary:
      type: object
      properties:
        id:
          type: integer
        title:
          type: string
        location:
          type: string
        start_date:
          type: string
          format: date-time


```

---

## A8: Vertical prototype

Our Vertical Prototype includes the implementation of the prototype priority features, some product priority features and theme requirements documents. This artifact aims to validate the architecture presented, also serving to gain familiarity with the technologies used in the project.

The implementation is based on the Laravel Framework and includes work on all layers of the architecture of the solution to implement: user interface, business logic, and data access. The prototype includes the implementation of pages for viewing, inserting, editing, and removing information, permission control for accessing the implemented pages, and the presentation of error and success messages.

### 1. Implemented Features

#### 1.1. Implemented User Stories

The user stories that were implemented in the prototype are described in the following table. 

| User Story reference | Name      | Priority    | Responsible        | Description                                           |
| -------------------- | --------- | ----------- | ------------------ | ----------------------------------------------------- |
| US001                | See Home | Prototype | João Sousa | As a user, I want to access the home page, so that I can see the public events. |
| US003             | Search Events | Prototype | João Sousa | As a user, I want to search for events using keywords, so that I can quickly find the event I'm specifically looking for. |
| US005                | Consult Public Events | Prototype | João Sousa | As a user, I want to browse and see information about public events, so that I can discover events of interest without needing to participate or be invited. |
| US101               | Logout | Prototype | João Sousa | As an authenticated user, I want to Log out, so that I can securely end my session when I am done. |
| US103               | Delete my Account | Porduct | Gonçalo Martins | As an authenticated user, I want to delete my account, so that I can permanently remove my personal data and stop using the platform. |
| US104               | View Profile | Prototype | João Sousa | As an authenticated user, I want to visit and view other users’ profiles, so that I can see their information. |
| US105               | Edit Profile | Prototype | João Sousa | As an authenticated user, I want to edit my profile, so that I can update my personal information. |
| US106               | Upload Profile Picture |Product | João Sousa | As an authenticated user, I want to upload a profile picture, so that I can personalize my account and make it easier for others to recognize me. |
| US107               | Create Event | Prototype | João Sousa | As an authenticated user, I want to create a new event by providing details such as title, description, date, time, location, and category, so that I can organize activities. |
| US108               | Join Public Events | Prototype | João Sousa | As an authenticated user, I want to join or aplly to a public event, so that I can participate in activities. |
| US111               | Invite users to public events | Prototype | Henrique Vilarinho | As an authenticated user, I want to be able to invite other users to public events, so that I can help others discover and participate in events even if I did not create them. |
| US112               | Report Events | Prototype | João Sousa | As an authenticated user, I want to be able to report public events. |
| US201              | Register/Login | Prototype | João Sousa | As a Visitor, I want to be able to sign up and log in, so that I can create an account and securely access my account. |
| US301              | Edit Event Details | Prototype | Pedro Marques | As an Owner, I want to be able to manage my created events (create, edit, and delete them), so that I can keep the event information accurate, up to date, and under my control. |
|US302             | Add User to Event | Prototype | Henrique Vilarinho | As an Owner, I want to be able to add users to my event, so that I can ensure the right participants are included and have access to the event details. |
|US303             | Manage Event Participants | Prototype | Pedro Marques | As an Owner, I want to be able to manage participants of my events, so that I can remove or approve users, and keep the event participation organized and accurate. |
|US304             | Create Polls | Product | Henrique Vilarinho | As an Owner, I want to be able to create polls for my events, so that I can gather feedback or votes from participants and make decisions based on their input. |
|US402            | Add Comments | Product | Gonçalo Martins | As an attendee, I want to be able to add comments, so that I communicate with the other ateendees of the event. |
|US403            | Answer Polls | Product | Henrique Vilarinho | As an attendee, I want to be able to answer polls, so that I can share my opinion and participate in event decisions or feedback. |
|US406            | View Attendees List | Product | João Sousa | As an attendee, I want to view attendees list, so that I can know who is participating in the event. |
|US407            | Leave Event | Product | João Sousa | As an attendee, I want to be able to leave an event, so that I can stop participating in it. |
|US408            | Edit and Delete Comments | Product | Gonçalo Martins | As an attendee, I want to be able to edit and delete my comments, so that I can correct mistakes, update information, or remove. |
|US503           | Manage event reports | Product | Gonçalo Martins | As an Administrator, I want to be able to manage event reports, so that I can change their status. |
|US504           | Delete Event | Product | Gonçalo Martins | As an Administrator, I want to be able to delete any event, so that I can remove inappropriate or obsolete events and maintain the integrity of the platform. |
|US505           | Search Users | Prototype | João Sousa | As an Administrator, I want to search for user accounts, so that I can find users to manage. |
|US506           | Manage User Access | Prototype | João Sousa | As an Administrator, I want to block or unblock user accounts, so that I can manage user access. |
|US507           | Delete User Account | Prototype | João Sousa | As an Administrator, I want to delete a user account. |
|US508           | Create User Account | Prototype | João Sousa | As an Administrator, I want to create a new user account. |
|US509           | View event reports | Product | Gonçalo Martins | As an Administrator, I want to be able to acess and view reports, so that I can manage them easily. |

#### 1.2. Implemented Web Resources

The web resources that were implemented in the prototype are described in the next section.


Module M01: Authentication and Individual Profile

| Web Resource Reference | URL | Permission |
| ---------------------- | --- | ---------- |
| R101: Login Form | GET /login | PUB |
| R102: Login Action | POST /login | PUB |
| R103: Logout Action | POST /logout | USR |
| R104: Register Form | GET /register | PUB |
| R105: Register Action | POST /register | PUB |
| R106: View My Profile | GET /profile | USR |
| R107: Update Profile Action | PATCH /profile | USR |
| R118: Delete Account Action | DELETE /profile | USR |
| R109: Show Edit Profile Form | GET /profile/edit | USR |
| R110: Delete Account Form | GET /profile/delete-account | USR |
| R111: View Public Profile | GET /users/{id} | PUB |



Module M02: Events Management  

| Web Resource Reference | URL | Permission |
| ---------------------- | --- | ---------- |
| R201: View Event Details | GET /events/{id} | PUB / USR |
| R202: Update Event  | PUT /events/{id} | OWN |
| R203: Delete Event | DELETE /events/{id} | OWN / ADM |
| R203: Create Event Form | GET /events/create | USR |
| R204: List All Events | GET /events | PUB |
| R205: Create Event | POST /events | USR |
| R206: Show Create Event Form | GET /events/create | USR |
| R207: Show Edit Event Form | GET /events/{id}/edit | OWN |
| R208: Search Events (AJAX) | GET /api/search | PUB |
| R209: View My Events | GET /my-events | USR |



Module M03: Partcipation and Social

| Web Resource Reference | URL | Permission |
| ---------------------- | --- | ---------- |
| R301: Join Event | POST /events/{id}/join | USR |
| R302: Leave Event | DELETE /events/{id}/leave | USR |
| R303: Remove Attendee (Kick) | DELETE /events/{event}/attendee/{user} | OWN |
| R304: Add Comment | POST /events/{id}/comments | USR (Participant) |
| R305: Update Comment | PUT /events/{event}/comments/{comment} | USR (Comment Owner) |
| R306: Delete Comment | DELETE /events/{event}/comments/{comment} | USR (Comment Owner) / OWN / ADM |
| R307: Create Poll | POST /events/{id}/poll | OWN |
| R308: Vote in Poll | POST /polls/{id}/vote | USR (Participant) |
| R309: Close Poll | PATCH /polls/{id}/close | OWN / ADM |
| R310: Delete Poll | DELETE /polls/{id} | OWN / ADM |
| R311: Report Event | POST /events/{id}/report | USR |
| R310: Delete Poll | DELETE /polls/{id} | OWN / ADM |
| R312: Add User to Event | POST /events/{id}/add-user | OWN |
| R313: Invite User to Event | POST /events/{id}/invite | OWN / USR (Participant)|
| R314: Accept Attendee Request | PATCH /events/{event}/attendee/{user}/accept | OWN |
| R315: Reject Attendee Request | DELETE /events/{event}/attendee/{user}/reject |OWN |
| R316: Accept Invitation | POST /invites/{invite}/accept | USR |
| R317: Decline Invitation | DELETE /invites/{invite}/decline | USR |

Module M04: Administration

| Web Resource Reference | URL | Permission |
| ---------------------- | --- | ---------- |
| R401: List Users (Dashboard) | GET /admin/users | ADM |
| R402: Create User | POST /admin/users | ADM |
| R403: Show Create User Form | GET /admin/users/create | ADM |
| R404: Block/Unblock User | PATCH /admin/users/{user}/block | ADM |
| R405: Delete User | DELETE /admin/users/{user} | ADM |
| R406: Update Report Status | PATCH /reports/{report}/status | ADM |

### 2. Prototype

The prototype Docker image is available at GitLab's Container Registry and can be run with:

```docker run -d --name lbaw25101 -p 8001:80 gitlab.up.pt:5050/lbaw/lbaw2526/lbaw25101```

The application will be available at http://localhost:8001

Credentials:

    -Admin user: alice@gatherly.app / password
    -Regular user: bob@gatherly.app / password

The submitted version of the code is available at: https://gitlab.up.pt/lbaw/lbaw2526/lbaw25101


---


## Revision history

Changes made to the first submission:
1. Item 1
1. ..

---

GROUP25101, 23/11/2025

* Pedro Marques, up202306326@up.pt
* João Sousa, up202304607@up.pt 
* Gonçalo Martins, up202306967@up.pt (Editor)
* Henrique Vilarinho, up202307037@up.pt