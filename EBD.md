# EBD: Database Specification Component

**Gatherly** aims to be a simple, collaborative, and accessible web platform for **managing** public and private **events**. It empowers users to easily **create**, **share**, and **participate** in events, while offering organizers intuitive tools to **manage participants and interactions**. The vision is to simplify event planning and foster meaningful connections.

## A4: Conceptual Data Model

The Conceptual Data Model involves the identification and description of entities and relationships that are relevant to the database's specification. A UML class diagram is utilized to document this model.

The development of the class diagram is an iterative process. It begins by including only the classes and their relationships to avoid overloading the diagram too early. In subsequent iterations, additional detail is incorporated, namely: class attributes, attribute domains, the multiplicity of associations, and further restrictions in OCL. It is recommended to use a professional, UML-supporting diagram tool.

### 1. Class diagram

The UML diagram in Figure 1 illustrates the Gatherly platform's main organizational entities, their attributes, domains, relationships, and relationship multiplicities.

<img width="1457" height="1079" alt="image" src="https://github.com/user-attachments/assets/50e5fbe6-b3b1-489c-8972-8f46c3544228" />

<div align="center"><i> Figure A4-1.1 : Gatherly conceptual data model in UML. </i></div>

### 2. Additional Business Rules

Additional business rules or restrictions that cannot be conveyed in the UML class diagram, are described in text as UML notes in the diagram or as independent notes in this section.

* BR01. A User cannot be re-invited to an event if they already have a pending invitation for that same event.
* BR02. Users who are already attending an event cannot be invited.
* BR03. Users must pay successfully to attend a paid event.
* BR04. Users can only vote once in each poll.
* BR05. There are limits on file size and type for uploads.
* BR06. After an event ends, it becomes read-only (no new comments, votes, or edits).

---

## A5: Relational Schema, validation and schema refinement

This artifact contains the Relational Schema, which was obtained by mapping the Conceptual Data Model. It includes each relation's schema, specifying its attributes, domains, primary keys, foreign keys, and other integrity rules (UNIQUE, DEFAULT, NOT NULL, and CHECK).


### 1. Relational Schema

A textual compact notation is used to document the relational schemas.

| Relation reference | Relation Compact Notation |
|---|---|
| R01 | roles(_<u>role_id</u>_, name **NN**, **CK** name IN Role_type) |
| R02 | categories(_<u>category_id</u>_, name **UK NN**, description) |
| R03 | users(_<u>user_id</u>_, name **NN**, email **UK NN**, password_hash **NN**, profile_picture, bio, created_at **NN**) |
| R04 | user_roles((_<u>user_id → Users</u>, <u>role_id → Roles</u>_)) |
| R05 | events(_<u>event_id</u>_, author_id → Users, title **NN**, description, start_date **NN**, end_date **NN**, location, visibility **NN**, status **NN**, capacity, price **CK** price >= 0, created_at **NN**, **CK** end_date > start_date, **CK** visibility IN Visibility_enum, **CK** status IN Event_status_enum) |
| R06 | user_events((_<u>event_id → Events</u>, <u>user_id → Users</u>_), status **NN**, joined_at **NN**, **CK** status IN User_event_status_enum ) |
| R07 | files(_<u>file_id</u>_, event_id → Events **NN**, name **NN**, path **UK NN**, uploaded_at **NN**) |
| R08 | polls(_<u>poll_id</u>_, event_id → Events **NN**, content **NN**, is_open **NN**, created_at **NN**) |
| R09 | poll_options(_<u>poll_option_id</u>_, poll_id → Polls **NN**, option_text **NN**) |
| R10 | votes((_<u>user_id → Users</u>, <u>poll_option_id → PollOptions</u>_), voted_at **NN**) |
| R11 | comments(_<u>comment_id</u>_, user_id → Users **NN**, event_id → Events **NN**, content **NN**, created_at **NN**) |
| R12 | invitations(_<u>invitation_id</u>_, sender_id → Users **NN**, receiver_id → Users **NN**, event_id → Events **NN**, status **NN**, sent_at **NN**, **CK** status IN Invitation_status_enum), **CK** (sender_id != receiver_id) |
| R13 | tickets(_<u>ticket_id</u>_, user_id → Users **NN**, event_id → Events **NN**, purchase_date **NN**, status **NN**, **CK** status IN Ticket_status_enum) |
| R14 | transaction(_<u>transaction_id</u>_, ticket_id → Tickets **UK NN**, payment_method **NN**, status **NN**, created_at **NN**, **CK** payment_method IN Payment_method_enum, **CK** status IN Transaction_status_enum) |
| R15 | notifications(_<u>notification_id</u>_, user_id → Users **NN**, is_read **NN**, created_at **NN**, priority **NN**), **CK** priority IN Priority |
| R16 | update_notifications(_<u>update_notifications_id</u>_, notification_id → Notifications **UK NN**, type **NN**, message **NN**, event_id → Events, poll_id → Polls, comment_id → Comments, invitation_id → Invitations, **CK** type IN Notification_type, **CK** (type-specific FKs) |
| R17 | event_categories((_<u>event_id → Events</u>, <u>category_id → Categories</u>_)) |
| R18 | report(_<u>report_id</u>_, event_id → events, reporter_user_id → users **NN**, reason **NN**, details, status **NN**, created_at **NN**, **UK**(event_id, reporter_user_id), **CK** reason IN report_reason_enum, **CK** status IN report_status_enum)

<div align="center"><i> Table A5-1.1: Gatherly Relational Schema. </i></div>

### 2. Domains

Specification of additional domains:

| Domain Name | Domain Specification |
|-------------|----------------------|
| Priority | ENUM ('High', 'Medium', 'Low') |
| Role_type | ENUM ('user', 'admin')|
| Notification_type | ENUM ('comment', 'poll', 'eventupdate', 'invitation')|
| Visibility_enum | ENUM ('public', 'private') |
| Event_status_enum | ENUM ('scheduled', 'ongoing', 'finished', 'cancelled') |
| User_event_status_enum | ENUM ('pending', 'confirmed', 'cancelled', 'rejected') |
| Invitation_status_enum | ENUM ('accepted', 'rejected', 'pending') |
| Payment_method_enum | ENUM ('credit_card', 'paypal') |
| Transaction_status_enum | ENUM ('pending', 'completed', 'cancelled') |
| Ticket_status_enum | ENUM ('used', 'expired', 'pending','valid','cancelled') |
| Report_reason_enum | ENUM ('spam','fraud','inappropriate','misleading','other') |
| Report_status_enum | ENUM ('pending','action_taken','rejected') |

<div align="center"><i> Table A5-2.1: Gatherly Data Domains. </i></div>

### 3. Schema validation

To validate the Relational Schema derived from the Conceptual Data Model, we identify all functional dependencies and normalize all relation schemas.

| **TABLE R01** | roles |
|---------------|------|
| **Keys** | {role_id} |
| **Functional Dependencies:** |  |
| FD0101 | {role_id} -> {name} |
| **NORMAL FORM** | BCNF |

<div align="center"><i> Table A5-3.1 </i></div>

| **TABLE R02** | categories |
|---------------|------|
| **Keys** | {category_id}, {name} |
| **Functional Dependencies:** |  |
| FD0201 | {category_id} -> {name, description} |
| FD0202 | {name} -> {category_id, description} |
| **NORMAL FORM** | BCNF |

<div align="center"><i> Table A5-3.2 </i></div>

| **TABLE R03** | users |
|---------------|------|
| **Keys** | {user_id}, {email} |
| **Functional Dependencies:** |  |
| FD0301 | {user_id} -> {name, email, password_hash, profile_picture, bio, created_at} |
| FD0302 | {email} -> {user_id, name, password_hash, profile_picture, bio, created_at} |
| **NORMAL FORM** | BCNF |

<div align="center"><i> Table A5-3.3 </i></div>

| **TABLE R04** | user_roles |
|---------------|------|
| **Keys** | {user_id, role_id} |
| **Functional Dependencies:** | none |
| **NORMAL FORM** | BCNF |

<div align="center"><i> Table A5-3.4 </i></div>

| **TABLE R05** | events |
|---------------|------|
| **Keys** | {event_id} |
| **Functional Dependencies:** |
| FD0501 | {event_id} -> {author_id, title, description, start_date, end_date, location, visibility, status, capacity, price, created_at}|
| **NORMAL FORM** | BCNF |

<div align="center"><i> Table A5-3.5 </i></div>

| **TABLE R06** | user_events |
|---------------|------|
| **Keys** | {event_id, user_id} |
| **Functional Dependencies:** |
| FD0601 | {event_id, user_id} -> {status, joined_at} |
| **NORMAL FORM** | BCNF |

<div align="center"><i> Table A5-3.6 </i></div>

| **TABLE R07** | files |
|---------------|------|
| **Keys** | {file_id}, {path} |
| **Functional Dependencies:** |
| FD0701 | {file_id} -> {event_id, name, path, uploaded_at} |
| FD0702 | {path} -> {file_id, event_id, name, uploaded_at} |
| **NORMAL FORM** | BCNF |

<div align="center"><i> Table A5-3.7 </i></div>

| **TABLE R08** | polls |
|---------------|------|
| **Keys** | {poll_id} |
| **Functional Dependencies:** |
| FD0801 | {poll_id} -> {event_id, content, is_open, created_at} |
| **NORMAL FORM** | BCNF |

<div align="center"><i> Table A5-3.8 </i></div>

| **TABLE R09** | poll_options |
|---------------|------|
| **Keys** | {poll_option_id} |
| **Functional Dependencies:** |
| FD0901 | {poll_option_id} -> {poll_id, option_text} |
| **NORMAL FORM** | BCNF |

<div align="center"><i> Table A5-3.9 </i></div>

| **TABLE R10** | votes |
|---------------|------|
| **Keys** | {user_id, poll_option_id} |
| **Functional Dependencies:** |
| FD01001 | {user_id, poll_option_id} -> {voted_at} |
| **NORMAL FORM** | BCNF |

<div align="center"><i> Table A5-3.10 </i></div>

| **TABLE R11** | comments |
|---------------|------|
| **Keys** | {comment_id} |
| **Functional Dependencies:** |
| FD01101 | {comment_id} -> {user_id, event_id, content, created_at} |
| **NORMAL FORM** | BCNF |

<div align="center"><i> Table A5-3.11 </i></div>

| **TABLE R12** | invitations |
|---------------|------|
| **Keys** | {invitation_id} |
| **Functional Dependencies:** |
| FD01201 | {invitation_id} -> {sender_id, receiver_id, event_id, status, sent_at} |
| **NORMAL FORM** | BCNF |

<div align="center"><i> Table A5-3.12 </i></div>

| **TABLE R13** | tickets |
|---------------|------|
| **Keys** | {invitation_id}, {user_id, event_id} |
| **Functional Dependencies:** |
| FD01301 | {ticket_id} -> {user_id, event_id, purchase_date, status} |
| FD01302 | {user_id, event_id} -> {ticket_id, purchase_date, status} |
| **NORMAL FORM** | BCNF |

<div align="center"><i> Table A5-3.13 </i></div>

| **TABLE R14** | transaction |
|---------------|------|
| **Keys** | {transaction_id}, {ticket_id} |
| **Functional Dependencies:** |
| FD01401 | {transaction_id} -> {ticket_id, payment_method, status, created_at} |
| FD01402 | {ticket_id} -> {transaction_id, payment_method, status, created_at} |
| **NORMAL FORM** | BCNF |

<div align="center"><i> Table A5-3.14 </i></div>

| **TABLE R15** | notifications |
|---------------|------|
| **Keys** | {notification_id} |
| **Functional Dependencies:** |
| FD01501 | {notification_id} -> {user_id, is_read, created_at, priority} |
| **NORMAL FORM** | BCNF |

<div align="center"><i> Table A5-3.15 </i></div>

| **TABLE R16** | update_notifications |
|---------------|------|
| **Keys** | {update_notifications_id}, {notification_id} |
| **Functional Dependencies:** |
| FD01601 | {update_notifications_id} -> {notification_id, type, message, event_id, poll_id, comment_id, invitation_id} |
| FD01602 | {notification_id} -> {update_notifications_id, type, message, event_id, poll_id, comment_id, invitation_id} |
| **NORMAL FORM** | BCNF |

<div align="center"><i> Table A5-3.16 </i></div>

| **TABLE R17** | event_categories |
|---------------|------|
| **Keys** | {event_id, category_id} |
| **Functional Dependencies:** | none |
| **NORMAL FORM** | BCNF |

<div align="center"><i> Table A5-3.17 </i></div>

| **TABLE R18** | report |
|---------------|------|
| **Keys** | {report_id}, {event_id, reporter_user_id} |
| **Functional Dependencies:** |
| FD01801 | {report_id} → {event_id, reporter_user_id, reason, details, status, created_at} |
| FDO1802 | {event_id, reporter_user_id} → {report_id, reason, details, status, created_at} |  
| **NORMAL FORM** | BCNF |

<div align="center"><i> Table A5-3.18 </i></div>
<br>
The relational schema is concluded to be in BCNF. This is justified by the individual validation of all relations, which confirmed that for every non-trivial functional dependency, the determinant is a superkey. Consequently, the schema does not require further normalization.

---

## A6: Indexes, triggers, transactions and database population

This artifact details the database's physical schema, indexes, user-defined functions, and the triggers supporting data integrity. It also defines the database transactions required to ensure integrity during concurrent access, with each transaction's isolation level explicitly stated and justified. Finally, the artifact contains the database's workload, a complete SQL creation script (defining all constraints, indexes, and triggers), and a separate SQL population script (with all necessary INSERT statements).

### 1. Database Workload

Understanding an application's workload and performance goals is essential for developing a good database design. This workload includes an estimate of the number of tuples for each relation, as well as its estimated growth.

| **Relation reference** | **Relation Name** | **Order of magnitude** | **Estimated growth** |
|------------------------|-------------------|------------------------|----------------------|
| R01 | roles | 1 (units) | 0 / day |
| R02 | categories | 10 (tens) | 0 / day |
| R03 | users | 10 k (tens of thousands) | 10 (tens) / day |
| R04 | user_roles | 10 k (tens of thousands) | 10 (tens) / day |
| R05 | events | 1 k (thousands) | 10 (tens) / day |
| R06 | user_events | 100 k (hundreds of thousands) | 100 (hundreds) / day |
| R07 | files | 1 k (thousands) | 10 (tens) / day |
| R08 | polls | 1 k (thousands) | 10 (tens) / day |
| R09 | poll_options | 10 k (tens of thousands) | 10 (tens) / day |
| R010 | votes | 100 k (hundreds of thousands) | 1 k (thousands) / day |
| R011 | comments | 10 k (tens of thousands) | 100 (hundreds) / day |
| R012 | invitations | 10 k (tens of thousands) | 10 (tens) / day |
| R013 | tickets | 10 k (tens of thousands) | 100 (hundreds) / day |
| R014 | transaction | 10 k (tens of thousands) | 100 (hundreds) / day |
| R015 | notifications | 100 k (hundreds of thousands) | 1 k (thousands) / day |
| R016 | update_notifications | 100 k (hundreds of thousands) | 1 k (thousands) / day |
| R017 | event_categories | 1 k (thousands) | 10 (tens) / day |
| R018 | report | 100 (hundreds)| 1 (units) / day|

<div align="center"><i> Table A6-1.1 : Gatherly Database Workload </i></div>

### 2. Proposed Indices

#### 2.1. Performance Indices

Performance indexes are used to optimize frequently executed SELECT queries. They are primarily recommended for queries that operate on large tables where they can significantly speed up data retrieval.

> Indices proposed to improve performance of the identified queries.

| **Index** | IDX01 |
|-----------|-------|
| **Relation** | notifications |
| **Attribute** | user_id, created_at |
| **Type** | B-tree |
| **Cardinality** | High |
| **Clustering** | No |
| **Justification** | This composite index optimizes the critical query for a user's personal notification feed, WHERE user_id = ? ORDER BY created_at DESC, on the large, high-write notifications table. A B-tree is essential as it optimizes both the user filter and the date sort simultaneously, avoiding a separate costly sort. Clustering is avoided due to the table's high write frequency. |
| `SQL code` | `CREATE INDEX idx_notifications_user_created ON notifications USING btree (user_id, created_at DESC)` |

<div align="center"><i> Table A6-2.1 : Performance IDX01 </i></div>

| **Index** | IDX02 |
|-----------|-------|
| **Relation** | events |
| **Attribute** | start_date |
| **Type** | B-tree |
| **Cardinality** | High |
| **Clustering** | Yes |
| **Justification** | This index optimizes the main homepage query, WHERE start_date >= NOW() ORDER BY start_date ASC. A B-tree is required for this date-based range and sorting. The table's high Read-to-Write ratio makes it a perfect candidate for clustering. |
| `SQL code` | `CREATE INDEX idx_events_start_date ON events USING btree (start_date); CLUSTER events USING idx_events_start_date;` |

<div align="center"><i> Table A6-2.2 : Performance IDX02 </i></div>

| **Index** | IDX03 |
|-----------|-------|
| **Relation** | votes |
| **Attribute** | poll_option_id |
| **Type** | Hash |
| **Cardinality** | Medium |
| **Clustering** | No |
| **Justification** | This index optimizes the frequent poll-counting query, SELECT COUNT(*) WHERE poll_option_id = ?. It prevents costly full table scans on the votes table. A Hash index is proposed as it provides the fastest possible lookup for this exact-match query. Clustering is avoided due to the table's high write frequency. |
| `SQL code` | `CREATE INDEX idx_votes_poll_option_id ON votes USING hash (poll_option_id);` |

<div align="center"><i> Table A6-2.3 : Performance IDX03 </i></div>

| **Index** | IDX04 |
|-----------|-------|
| **Relation** | comments |
| **Attribute** | event_id, created_at |
| **Type** | B-tree |
| **Cardinality** | High |
| **Clustering** | No |
| **Justification** | This index optimizes the event comments feed, a frequent query on the comments table using, WHERE event_id = ? ORDER BY created_at DESC. This composite B-tree index is critical as it retrieves comments pre-sorted, avoiding a costly sorting operation. Clustering is avoided due to the table's high write frequency. |
| `SQL code` | `CREATE INDEX idx_comments_event_created ON comments USING btree (event_id, created_at DESC);` |

<div align="center"><i> Table A6-2.4 : Performance IDX04 </i></div>

| **Index** | IDX05 |
|-----------|-------|
| **Relation** | invitations |
| **Attribute** | receiver_id |
| **Type** | B-tree |
| **Cardinality** | Medium |
| **Clustering** | No |
| **Justification** | This index optimizes the user's "My Invites" inbox query, WHERE receiver_id = ?. This B-tree index prevents a costly full table scan on the invitations table (10k magnitude) during this frequent operation. Clustering is not proposed due to the table's medium/high write frequency. |
| `SQL code` | `CREATE INDEX idx_invitations_receiver_id ON invitations USING btree (receiver_id);` |

<div align="center"><i> Table A6-2.5 : Performance IDX05 </i></div>

#### 2.2. Full-text Search Indices

Full-Text Search (FTS) provides relevance-ranked results for keyword searches. This relevance can be calculated using weighted data from multiple tables. The foundational step is to define what a 'document', the searchable unit, represents within Gatherly search context.

| **Index** | IDX01 |
|-----------|-------|
| **Relation** | events |
| **Attribute** | title, description |
| **Type** | GIN |
| **Clustering** | No |
| **Justification** | Provides FTS for finding events by title or description. A GIN index is ideal as the events table has a low write frequency, prioritizing fast search performance over the negligible update cost. |
| `SQL code` | See SQL Code Block IDX01 below. |~

<div align="center"><i> Table A6-2.6 : FTS IDX01 </i></div>

**SQL Code Block IDX01**
```sql
-- Add column to events to store ts_vectors.
ALTER TABLE events
ADD COLUMN tsvectors TSVECTOR;

-- Create a function to update ts_vectors.
CREATE FUNCTION events_search_update() RETURNS TRIGGER AS $$
BEGIN
 IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = (
         setweight(to_tsvector('english', coalesce(NEW.title, '')), 'A') ||
         setweight(to_tsvector('english', coalesce(NEW.description, '')), 'B')
        );
 END IF;
 IF TG_OP = 'UPDATE' THEN
        -- Only recompute vector if the relevant fields changed (NULL-safe check)
        IF (NEW.title IS DISTINCT FROM OLD.title OR NEW.description IS DISTINCT FROM OLD.description) THEN
         NEW.tsvectors = (
          setweight(to_tsvector('english', coalesce(NEW.title, '')), 'A') ||
          setweight(to_tsvector('english', coalesce(NEW.description, '')), 'B')
         );
        END IF;
 END IF;
 RETURN NEW;
END $$
LANGUAGE plpgsql;

-- Create a trigger
CREATE TRIGGER events_search_update
 BEFORE INSERT OR UPDATE ON events
 FOR EACH ROW
 EXECUTE PROCEDURE events_search_update();

-- Create a GIN index for ts_vectors.
CREATE INDEX idx_events_gin_search ON events USING GIN (tsvectors);
```

| **Index** | IDX02 |
|-----------|-------|
| **Relation** | users |
| **Attribute** | name, bio |
| **Type** | GIN |
| **Clustering** | No |
| **Justification** | Provides FTS for finding users by name or bio keywords. As the users table has a low write frequency, GIN is the ideal index. It prioritizes fast query performance for this "Find People" feature over the negligible update cost. |
| `SQL code` | See SQL Code Block IDX02 below. |

<div align="center"><i> Table A6-2.7 : FTS IDX02 </i></div>

**SQL Code Block IDX02**
```sql
-- Add column to users to store ts_vectors.
ALTER TABLE users
ADD COLUMN tsvectors TSVECTOR;

-- Create a function to update ts_vectors.
CREATE FUNCTION users_search_update() RETURNS TRIGGER AS $$
BEGIN
 IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = (
         setweight(to_tsvector('english', coalesce(NEW.name, '')), 'A') ||
         setweight(to_tsvector('english', coalesce(NEW.bio, '')), 'B')
        );
 END IF;
 IF TG_OP = 'UPDATE' THEN
        -- Only recompute vector if the relevant fields changed (NULL-safe check)
        IF (NEW.name IS DISTINCT FROM OLD.name OR NEW.bio IS DISTINCT FROM OLD.bio) THEN
         NEW.tsvectors = (
          setweight(to_tsvector('english', coalesce(NEW.name, '')), 'A') ||
          setweight(to_tsvector('english', coalesce(NEW.bio, '')), 'B')
         );
        END IF;
 END IF;
 RETURN NEW;
END $$
LANGUAGE plpgsql;

-- Create a trigger
CREATE TRIGGER users_search_update
 BEFORE INSERT OR UPDATE ON users
 FOR EACH ROW
 EXECUTE PROCEDURE users_search_update();

-- Create a GIN index for ts_vectors.
CREATE INDEX idx_users_gin_search ON users USING GIN (tsvectors);
```

### 3. Triggers

Triggers and user-defined functions are tools for automating database actions. Triggers are set up to run automatically when data is changed and they often use custom-built functions to perform complex checks or tasks. With this combination we are able to enforce business rules directly in the database.

| **Trigger** | TRIGGER01 |
|-------------|-----------|
| **Description** | Enforces BR02 (Event Capacity). Before a user is registered in an event, this trigger verifies if the current number of participants has reached the maximum capacity defined in the Event table. If the event is full, the insertion is blocked and an error is returned. |
| `SQL code` | See SQL Code Block TRIGGER01 below. |

<div align="center"><i> Table A6-3.1 : TRIGGER01 </i></div>

**SQL CODE BLOCK TRIGGER01**
```sql
CREATE FUNCTION check_event_capacity() RETURNS TRIGGER AS
$BODY$
DECLARE
    event_capacity    INT;
    current_confirmed INT;
BEGIN
    -- Only run the check if a user is being confirmed
    IF (TG_OP = 'INSERT' AND NEW.status = 'confirmed') OR
       (TG_OP = 'UPDATE' AND NEW.status = 'confirmed' AND OLD.status != 'confirmed') THEN

        -- Get the event's capacity and lock the parent Event row
        SELECT capacity
        INTO event_capacity
        FROM Event
        WHERE id = NEW.event_id
        FOR UPDATE;

        -- Count only confirmed participants
        SELECT COUNT(*)
        INTO current_confirmed
        FROM UserEvent
        WHERE event_id = NEW.event_id AND status = 'confirmed';

        -- Check the BR
        IF current_confirmed >= event_capacity THEN
            RAISE EXCEPTION 'Event has reached its maximum capacity of confirmed attendees.';
        END IF;

    END IF;

    -- Allow the operation
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER trigger_check_capacity
    BEFORE INSERT OR UPDATE ON UserEvent
    FOR EACH ROW
    EXECUTE PROCEDURE check_event_capacity();
```

| **Trigger** | TRIGGER02 |
|-------------|-----------|
| **Description** | Enforces BR06 (Read-only events). This trigger blocks INSERT operations on the Comment table if the parent event's status is finished or cancelled, ensuring the event is read-only. |
| `SQL code` | See SQL Code Block TRIGGER02 below. |

<div align="center"><i> Table A6-3.2 : TRIGGER02 </i></div>

**SQL CODE BLOCK TRIGEER02**
```sql
CREATE FUNCTION check_event_readonly_comment() RETURNS TRIGGER AS
$BODY$
DECLARE
    current_event_status event_status_enum;
BEGIN
    -- Get the current status of the event
    SELECT status INTO current_event_status
    FROM Event
    WHERE id = NEW.event_id;

    -- Check the BR
    IF current_event_status = 'finished' OR current_event_status = 'cancelled' THEN
        RAISE EXCEPTION 'Cannot comment on an event that is finished or cancelled.';
    END IF;

    -- Allow the insertion
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER trigger_check_readonly_comment
    BEFORE INSERT ON Comment
    FOR EACH ROW
    EXECUTE PROCEDURE check_event_readonly_comment();
```

| **Trigger** | TRIGGER03 |
|-------------|-----------|
| **Description** | Enforces BR06 (Read-only events). This trigger blocks INSERT operations on the Vote table if the parent event's status is finished or cancelled. This is the companion trigger to TRIGGER02, completing the "read-only" business rule. |
| `SQL code` | See SQL Code Block TRIGGER03 below. |

<div align="center"><i> Table A6-3.3 : TRIGGER03 </i></div>

**SQL CODE BLOCK TRIGGER03**
```sql
CREATE FUNCTION check_event_readonly_vote() RETURNS TRIGGER AS
$BODY$
DECLARE
    current_event_status event_status_enum;
BEGIN
    -- Get the event status, joining Vote -> PollOption -> Poll -> Event
    SELECT e.status INTO current_event_status
    FROM Event e
    JOIN Poll p ON e.id = p.event_id
    JOIN PollOption po ON p.id = po.poll_id
    WHERE po.id = NEW.option_id;

    -- Check the BR
    IF current_event_status = 'finished' OR current_event_status = 'cancelled' THEN
        RAISE EXCEPTION 'Cannot vote in a poll for an event that is finished or cancelled.';
    END IF;

    -- Allow the insertion
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER trigger_check_readonly_vote
    BEFORE INSERT ON Vote
    FOR EACH ROW
    EXECUTE PROCEDURE check_event_readonly_vote();
```

| **Trigger** | TRIGGER04 |
|-------------|-----------|
| **Description** | Enforces BR04 (Comment Participation). This trigger ensures that only confirmed participants can post comments on an event. It fires before an INSERT on the Comment table and verifies if the user_id is an authorized attendee for that event_id. |
| `SQL code` | See SQL Code Block TRIGGER04 below. |

<div align="center"><i> Table A6-3.4 : TRIGGER04 </i></div>

**SQL CODE BLOCK TRIGGER04**
```sql

CREATE FUNCTION check_attendee_comment() RETURNS TRIGGER AS
$BODY$
DECLARE
    attendee_status user_event_status_enum;
BEGIN
    SELECT status INTO attendee_status
    FROM UserEvent
    WHERE user_id = NEW.user_id AND event_id = NEW.event_id;

    IF attendee_status IS NULL OR attendee_status != 'confirmed' THEN
        RAISE EXCEPTION 'Only confirmed attendees can comment on this event.';
    END IF;

    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER trigger_check_attendee_comment
    BEFORE INSERT ON Comment
    FOR EACH ROW
    EXECUTE PROCEDURE check_attendee_comment();
```

| **Trigger** | TRIGGER05 |
|-------------|-----------|
| **Description** | Enforces BR04 (Poll Participation). This is a critical trigger that ensures only confirmed participants can vote. Before an INSERT on the Vote table, it performs a complex check to find the event_id associated with the vote's option_id, and then validates the voter's status in the UserEvent table. |
| `SQL code` | See SQL Code Block TRIGGER05 below. |

<div align="center"><i> Table A6-3.5 : TRIGGER05 </i></div>

**SQL CODE BLOCK TRIGGER05**
```sql
CREATE FUNCTION check_attendee_vote() RETURNS TRIGGER AS
$BODY$
DECLARE
    is_confirmed_attendee BOOLEAN;
BEGIN
    SELECT EXISTS (
        SELECT 1
        FROM UserEvent ue
        JOIN Poll p ON ue.event_id = p.event_id
        JOIN PollOption po ON p.id = po.poll_id
        WHERE
            po.id = NEW.option_id      
            AND ue.user_id = NEW.user_id 
            AND ue.status = 'confirmed'
    ) INTO is_confirmed_attendee;

    IF NOT is_confirmed_attendee THEN
        RAISE EXCEPTION 'Only confirmed attendees can vote in this poll.';
    END IF;

    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER trigger_check_attendee_vote
    BEFORE INSERT ON Vote
    FOR EACH ROW
    EXECUTE PROCEDURE check_attendee_vote();
```

### 4. Transactions

Transactions are used to group multiple database operations into a single 'unit of work.' This is crucial for data integrity: either all operations in that unit succeed and are permanently applied, or none of them are.

| TRAN01 | Purchase a Ticket |
|---------------|------------------|
| Justification | This is a critical "all-or-nothing" transaction, ensuring a Ticket and its corresponding Transaction are created atomically. A ROLLBACK is required if either insertion fails, preventing unpaid tickets. REPEATABLE READ isolation is used to ensure event data, like capacity, remains stable during the operation. |
| Isolation level | REPEATABLE READ |
| `Complete SQL Code` | See SQL Code Block TRAN01 below. |

<div align="center"><i> Table A6-4.1 : TRAN01 </i></div>

**SQL C0DE BLOCK TRAN01**
```sql
INSERT INTO Ticket (user_id, event_id, status)
VALUES ($user_id, $event_id, 'pending')
RETURNING id;

INSERT INTO Transaction (ticket_id, payment_method, status)
VALUES (new_ticket_id, $payment_method, 'pending');
```

| TRAN02 | Create Poll with Options |
|---------------|------------------|
| Justification | This "all-or-nothing" transaction ensures a Poll and its PollOptions are created atomically. A ROLLBACK prevents orphaned polls if any PollOption insertion fails. This simple operation only requires the default READ COMMITTED isolation level. |
| Isolation level | READ COMMITTED |
| `Complete SQL Code` | See SQL Code Block TRAN02 below. |

<div align="center"><i> Table A6-4.2 : TRAN02 </i></div>

**SQL CODE BLOCK TRAN02**
```sql
INSERT INTO Poll (event_id, content, is_open)
VALUES ($event_id, $poll_content, true)
RETURNING id;

INSERT INTO PollOption (poll_id, option_text)
VALUES (new_poll_id, $option_text_1);

INSERT INTO PollOption (poll_id, option_text)
VALUES (new_poll_id, $option_text_2);
````

| TRAN03 | Create a Notification |
|---------------|------------------|
| Justification | This "all-or-nothing" transaction ensures a Notification and its content in UpdateNotification are created atomically. A ROLLBACK is required if the second insert fails, preventing orphaned/empty notifications. This simple operation only requires the default READ COMMITTED isolation level. |
| Isolation level | READ COMMITTED |
| `Complete SQL Code` | See SQL Code Block TRAN03 below. |

<div align="center"><i> Table A6-4.3 : TRAN03 </i></div>

**SQL CODE BLOCK TRAN 03**
```sql
INSERT INTO Notification (user_id, is_read, priority)
VALUES ($user_id_to_notify, false, 'normal')
RETURNING id;

INSERT INTO UpdateNotification (notification_id, type, message, comment_id)
VALUES (new_notification_id, 'comment', $message_text, $comment_id);
```

| TRAN04 | Delete and Anonymize User |
|---------------|------------------|
| Justification | This is a critical privacy-related transaction. It does not delete the user row, but anonymizes it by scrubbing Personal Information like email, name, and password. Shared data remains linked to the anonymized user, preserving data integrity for other users. The SERIALIZABLE isolation level is mandatory to safely validate the 'event owner' business rule without race conditions, which prevents orphaned events. |
| Isolation level | SERIALIZABLE |
| `Complete SQL Code` | See SQL Code Block TRAN04 below. |

<div align="center"><i> Table A6-4.4 : TRAN04 </i></div>

**SQL CODE BLOCK TRAN 04**
```sql
-- Check BR: Fail if user is the owner of any active event.
SELECT 1 FROM Event e
WHERE e.creator_id = $user_id_to_delete
  AND e.status IN ('scheduled', 'ongoing')
HAVING COUNT(*) > 0;

-- Anonymize
UPDATE Users
SET
    name = 'DeletedUser_' || $user_id_to_delete,
    email = $user_id_to_delete || '@deleted.gatherly.app',
    password_hash = '---ANONYMIZED---',
    bio = NULL,
    profile_picture = NULL
WHERE id = $user_id_to_delete;

-- Delete purely personal data
DELETE FROM Notification WHERE user_id = $user_id_to_delete;
DELETE FROM Invitation WHERE receiver_id = $user_id_to_delete;
DELETE FROM Report WHERE reporter_user_id = $user_id_to_delete;
```

## Annex A. SQL Code

### A.1. Database schema

<img width="2262" height="18382" alt="image" src="https://github.com/user-attachments/assets/0690cd76-8e74-4fc5-8212-5f6adcf25552" />
### A.2. Database population

<img width="2051" height="620" alt="image" src="https://github.com/user-attachments/assets/227d43f1-4340-4ad4-a67a-51e867297ac5" />

---

## Revision history

Changes made to the first submission:

1. Item 1
2. ..

---

GROUP25101, 27/10/2025

* Pedro Marques, up202306326@up.pt
* João Sousa, up202304607@up.pt (Editor)
* Gonçalo Martins, up202306967@up.pt
* Henrique Vilarinho, up202307037@up.pt