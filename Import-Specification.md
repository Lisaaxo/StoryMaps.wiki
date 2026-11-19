Import Specification
Version 2.0
1. Overview
Content enters the database only through the importer, from CSV files that stay the editable source of truth. A story is never edited in place: change the files and import again. The importer is a command line tool in the importer folder. The database enforces structure (keys, scope, ranges, positions); the importer checks the rules the database cannot.
Files never contain database ids. Rows are matched by natural keys, or by local_key values that exist only inside one story's files. Ids of rows that are updated are kept; rows that are deleted and recreated get new ids.
2. Folders and commands
database/imports/<media>/
  map/       media.csv, map.csv, map_categories.csv, map_locations.csv
  <story>/   story.csv, story_units.csv, story_locations.csv, journeys.csv,
             characters.csv, journey_points.csv, journey_point_links.csv, events.csv
Folder names are labels only; identity comes from the file contents. A story folder is any folder next to map that contains story.csv. Stories are processed in alphabetical folder order.
Usage: npm run import -- <command> <path> [--dry-run]
•	validate <media folder>: checks all files. Needs no database.
•	map <media folder>: imports the media, map, categories and locations.
•	story <story folder>: imports or replaces one story. The media and its map must already exist.
•	rebuild <media folder>: removes the media's stories, map locations and map categories, then imports the map and every story. Creates the media if it does not exist yet.
•	--dry-run runs the complete import and then rolls it back, so database errors show up and nothing is saved.
3. Transactions and errors
•	Every database import is one transaction. Any error rolls everything back and leaves existing data untouched.
•	Order of work: read all files; run the checks in section 6.2 and report all errors together (file, row, message); only when there are none, open the transaction and write.
•	Writes lock the media row until the transaction ends, so imports for the same media run one after another. Two first-time imports of a new media queue up as well, because the media is created by an upsert on its title.
•	The first database error stops the import and is reported with the file and row, for example journey_points.csv row 2: ... [ck_journey_point_position]. The rules in section 6.3 are left to the database on purpose.
•	Story references are checked against the map files on disk, and names are resolved against the database when written. After changing the map files, run the map import before importing stories.
4. Map import
Files (* = required):
•	media.csv (one row): title*, description, thumbnail
•	map.csv (one row): image_source*, initial_center_x*, initial_center_y*, initial_zoom*
•	map_categories.csv: name*, type* (Map Location or Event), marker_image*
•	map_locations.csv: name*, category_name*, x*, y*, description, image
Identity: a media by title, a category by (type, name), a location by name within the map.
The import inserts new rows and updates existing ones by these keys; ids are kept. It never deletes and never renames: a row removed from the files stays in the database, and a changed name creates a new row. To remove or rename map content, edit the files and run rebuild.
5. Story import and rebuild
A story is identified by (media_title, name). If the media or its map does not exist, the import stops before writing and asks for the map import first.
Files (* = required; every file except story.csv and journey_point_links.csv also has a required local_key*):
•	story.csv (one row): media_title*, name*, description
•	story_units.csv: name*, group_name, sequence_number*
•	story_locations.csv: map_location_name*, story_unit_local_key, state, additional_description, image
•	journeys.csv: name*, color* (#RRGGBB), line_style*, description
•	characters.csv: journey_local_key*, name*, story_unit_local_key (introduction), description, image
•	journey_points.csv: map_location_name, or both x and y; story_unit_local_key
•	journey_point_links.csv: journey_local_key*, journey_point_local_key*, sequence_number*
•	events.csv: category_name*, name*, description*, story_location_local_key, or both x and y; story_unit_local_key, image
Local keys link rows inside one story's files and are not stored. Map locations and map categories are referenced by name.
Replacing a story. An existing story keeps its row and id, and its description is updated. Its content is deleted and reinserted in one transaction. No cascading deletes are used.
•	Delete order: events, story locations, journey point links, characters, journey points, journeys, story units.
•	Insert order: the story (if new), story units, story locations, journeys, characters, journey points, journey point links, events.
Rebuild. Locks the media, deletes every story of the media (same order, then the story row), then its map locations and map categories, and finally runs the map import and every story import. All of it happens in one transaction, so a story whose folder was removed disappears too.
6. Rules
6.1 File format
•	UTF-8 (a byte order mark is accepted), comma-delimited, decimal dots. Semicolon-delimited files are rejected with a hint about spreadsheet export settings.
•	Headers must match exactly: none missing, none unknown, none duplicated. The order is free. Headers and values are trimmed, every row needs the same number of columns, and blank lines are skipped.
•	Empty optional fields become NULL. Empty required fields are errors. The required columns are listed next to the headers in importer/src/schema.ts.
•	Supported marker icons and line styles are listed in database/supported-values.json (marker_images, line_styles).
6.2 Checked by the importer, before writing
Map files:
•	media.csv and map.csv each have exactly one row, and there is at least one map location.
•	(type, name) is unique in map_categories.csv, and name is unique in map_locations.csv. The import updates by these keys, so duplicates would silently overwrite each other.
•	Every location's category_name is a Map Location category in map_categories.csv.
•	marker_image is in the supported list.
Story files:
•	story.csv has exactly one row, and its media_title equals the title in map/media.csv.
•	local_key is unique within each file.
•	References resolve: map location names against map_locations.csv, event category names against the Event categories in map_categories.csv, and story unit, journey, journey point and story location keys within the story.
•	line_style is in the supported list.
•	Story unit sequence_number: whole numbers, consecutive from 1.
•	group_name is filled in for all story units or for none, and units with the same group are consecutive in sequence order.
•	Counts: at least one story location, journey and event; every journey has at least one character and at least two links; every journey point is linked to a journey.
•	Journey start: if any character of a journey has an introduction unit, the journey's first point (lowest link sequence) must have a unit, and its sequence number must be the same as or later than the latest introduction. A character without a unit imposes no restriction.
•	Events: an event's unit must not be earlier than its story location's unit. An event without a unit inherits its location's restriction.
6.3 Enforced by the database
Reported with the file and row when the import writes:
•	exactly one position source for journey points and events (a map location or story location, or both x and y)
•	coordinates within 0–1, #RRGGBB journey colors, finite initial zoom
•	unique names: media titles, story names within a media, locations within a map, categories by type and name
•	category types (Map Location categories for locations, Event for events) and same-map and same-story scope of every reference
•	positive and unique link sequence numbers within a journey, a journey point linked at most once per journey, and positive and unique story unit sequence numbers
6.4 Curation (not checked)
•	Characters sharing a journey follow the identical complete route.
•	Shared journey points are the same occurrence in place and story.
•	Content is accurate and internally consistent.
