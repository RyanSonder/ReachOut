# Database Schema

This relational database schema will contain data about persons, contacts, associations, events, topics, and their relationships.

## Table Overview

### Person
Stores information about each person.

- `person_id` (PK)
- `name`
- `level`
- `last_contact`
- `first_contact`
- `communication_style`
- `birthday`

### Contact
Stores contact methods for each person.

- `contact_id` (PK)
- `person_id` (FK → Person)
- `platform`
- `details`
- `is_preferred`

### Association
Stores groups or associations a person belongs to.

- `association_id` (PK)
- `name`

### Event
Stores information about events involving persons.

- `event_id` (PK)
- `name`
- `start_time`
- `end_time`
- `location`
- `online_link`

### Topic
Stores topics of conversation.

- `topic_id` (PK)
- `name`

## Junction Overview

### PersonAssociation
Connects persons to associations.

- `person_id` (FK → Person)
- `association_id` (FK → Association)

### PersonTopic
Connects persons to topics.

- `person_id` (FK → Person)
- `topic_id` (FK → Topic)

### EventAttendees
Connects persons to events.

- `person_id` (FK → Person)
- `event_id` (FK → Event)
