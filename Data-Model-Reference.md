Data Model Reference
Version 3.2
1. Purpose
The application presents interactive maps for fictional media universes. A Media groups one shared Map and one or more Stories. Each Story is a content layer (for example a show or a film) that uses that Map. The database stores the content model and enforces relational integrity. Source files are the maintained content record; imports create or replace database content (see the Import Specification).
2. Entities and relationships
 ```mermaid
 erDiagram
    MEDIA {
        BIGINT id PK
        VARCHAR_255 title UK
        TEXT description
        TEXT thumbnail
    }

    MAP {
        BIGINT id PK
        BIGINT media_id FK,UK
        TEXT image_source
        DOUBLE_PRECISION initial_center_x
        DOUBLE_PRECISION initial_center_y
        DOUBLE_PRECISION initial_zoom
    }

    STORY {
        BIGINT id PK
        BIGINT media_id FK
        BIGINT map_id FK
        VARCHAR_255 name
        TEXT description
    }

    MAP_CATEGORY {
        BIGINT id PK
        BIGINT map_id FK
        VARCHAR_255 name
        VARCHAR_50 type
        TEXT marker_image
    }

    MAP_LOCATION {
        BIGINT id PK
        BIGINT map_id FK
        BIGINT category_id FK
        VARCHAR_50 category_type
        VARCHAR_255 name
        TEXT description
        DOUBLE_PRECISION x
        DOUBLE_PRECISION y
        TEXT image
    }

    STORY_UNIT {
        BIGINT id PK
        BIGINT story_id FK
        VARCHAR_255 name
        VARCHAR_255 group_name
        INTEGER sequence_number
    }

    STORY_LOCATION {
        BIGINT id PK
        BIGINT story_id FK
        BIGINT map_id FK
        BIGINT map_location_id FK
        BIGINT story_unit_id FK
        TEXT state
        TEXT additional_description
        TEXT image
    }

    JOURNEY {
        BIGINT id PK
        BIGINT story_id FK
        VARCHAR_255 name
        TEXT description
        VARCHAR_7 color
        VARCHAR_50 line_style
    }

    CHARACTER {
        BIGINT id PK
        BIGINT journey_id FK
        BIGINT story_id FK
        BIGINT story_unit_id FK
        VARCHAR_255 name
        TEXT description
        TEXT image
    }

    JOURNEY_POINT {
        BIGINT id PK
        BIGINT story_id FK
        BIGINT map_id FK
        BIGINT map_location_id FK
        BIGINT story_unit_id FK
        DOUBLE_PRECISION x
        DOUBLE_PRECISION y
    }

    JOURNEY_POINT_LINK {
        BIGINT id PK
        BIGINT journey_id FK
        BIGINT journey_point_id FK
        BIGINT story_id FK
        INTEGER sequence_number
    }

    EVENT {
        BIGINT id PK
        BIGINT story_id FK
        BIGINT map_id FK
        BIGINT category_id FK
        VARCHAR_50 category_type
        BIGINT story_location_id FK
        BIGINT story_unit_id FK
        VARCHAR_255 name
        TEXT description
        TEXT image
        DOUBLE_PRECISION x
        DOUBLE_PRECISION y
    }

    MEDIA ||--|| MAP : has
    MEDIA ||--|{ STORY : contains

    MAP ||--o{ MAP_CATEGORY : defines
    MAP ||--o{ MAP_LOCATION : contains
    MAP_CATEGORY ||--o{ MAP_LOCATION : classifies

    STORY ||--o{ STORY_UNIT : defines
    STORY ||--|{ STORY_LOCATION : contains
    MAP_LOCATION ||--o{ STORY_LOCATION : represents
    STORY_UNIT o|--o{ STORY_LOCATION : reveals

    STORY ||--|{ JOURNEY : contains
    JOURNEY ||--|{ CHARACTER : represents
    STORY_UNIT o|--o{ CHARACTER : introduces

    STORY ||--o{ JOURNEY_POINT : scopes
    MAP_LOCATION o|--o{ JOURNEY_POINT : identifies
    STORY_UNIT o|--o{ JOURNEY_POINT : reveals

    JOURNEY ||--|{ JOURNEY_POINT_LINK : orders
    JOURNEY_POINT ||--|{ JOURNEY_POINT_LINK : references

    STORY ||--|{ EVENT : contains
    MAP_CATEGORY ||--o{ EVENT : classifies
    STORY_LOCATION o|--o{ EVENT : locates
    STORY_UNIT o|--o{ EVENT : reveals
```
The ERD (12 tables, including the repeated scope columns) is the diagram of record. In words:
Media and map
•	Media: a shared universe. Unique title. Has exactly one Map and one or more Stories.
•	Map: the shared map image and initial view (center, zoom). Contains map categories and map locations.
•	Map Category: defined on a map, of type Map Location or Event, with a marker icon key from the curated collection. Unique by (type, name) within the map.
•	Map Location: a named position on the map (coordinates 0–1) with one Map Location category. Name unique within the map.
Story content
•	Story: a story or content layer of a media, using that media's map. Name unique within the media.
•	Story Unit: a flat, ordered progression threshold, for example an episode. The sequence number is positive and consecutive from 1. The optional group_name (for example a season) is a label only, not a hierarchy. Story locations, characters, journey points and events may each reference one story unit as their reveal or introduction threshold.
•	Story Location: a story-specific use or state of a map location.
•	Journey: a route with a name, optional description, display color and line style.
•	Character: a character on a journey, with an optional introduction story unit.
•	Journey Point: a point on a route, positioned by a map location or by its own coordinates, with an optional reveal story unit.
•	Journey Point Link: places a point at a position in a journey's sequence. A point can be shared by several journeys of the same story.
•	Event: has an Event category and is positioned by a story location or by its own coordinates, with an optional reveal story unit.
3. Conventions
•	PostgreSQL; singular snake_case table and column names.
•	Primary keys are BIGINT GENERATED ALWAYS AS IDENTITY; foreign keys are BIGINT.
•	Names and titles are VARCHAR(255); constrained values are VARCHAR(50); descriptions and image keys are TEXT.
•	Coordinates are DOUBLE PRECISION, normalised to 0–1 inclusive.
•	Images live outside the database; columns hold hardcoded URLs, never binary data. 
4. Integrity enforced by SQL
The schema uses primary keys, foreign keys, composite foreign keys, unique constraints and CHECK constraints. There are no triggers, SQL functions or cascading deletes.
Repeated scope columns. Some columns are repeated on purpose, so that composite foreign keys can enforce same-map and same-dataset relationships:
•	story.media_id and map_id: a story uses its media's map.
•	map_id on story_location, journey_point and event: the story and any referenced map location or category are on the same map.
•	story_id on character and journey_point_link: their journey, point and story unit belong to one story.
•	category_type on map_location and event: fixed to Map Location or Event, so a category of the wrong type cannot be referenced.
Unique constraints.
•	Natural keys: media(title); map(media_id); story(media_id, name); map_category(map_id, type, name); map_location(map_id, name); story_unit(story_id, sequence_number); journey_point_link(journey_id, sequence_number) and (journey_id, journey_point_id).
•	Keys that exist to be referenced by composite foreign keys: map(media_id, id); story(id, map_id); map_category(map_id, id, type); map_location(id, map_id); and (id, story_id) on story_unit, story_location, journey and journey_point.
Also enforced: valid category types; positive sequence numbers; #RRGGBB journey colors; coordinate ranges; finite initial zoom; exactly one position source for journey points and events (a map location or story location, or their own x and y).
5. Rules outside the database
Completeness, story unit order and grouping, reveal thresholds, supported icon and line-style values and the import lifecycle are validated by the importer. The Import Specification is authoritative for them.
These curation rules are validated by neither: characters sharing a journey follow the identical complete route; shared journey points are the same occurrence in place and story; content is accurate and internally consistent.
