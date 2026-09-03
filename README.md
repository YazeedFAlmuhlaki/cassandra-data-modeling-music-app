# Cassandra Data Modeling for a Music Streaming App

Three Apache Cassandra tables, each designed backwards from a single query, loaded from a month of user activity logs for a music streaming service.

## The data

`event_data/` holds 30 daily CSV files covering 1 to 30 November 2018, 8,056 rows in total across 17 columns. The first part of the notebook concatenates them into a single file, keeps 11 of the columns, and drops any row with an empty artist field. That filter turns out to be exact: every dropped row is a non-playback event such as Home, Login, Settings or Logout, so what survives is the 6,820 rows where a song was actually played.

The result is written to `event_datafile_new.csv`, and all three tables load from that one file. It covers 96 users, 776 listening sessions, 5,190 distinct songs and 3,148 artists.

## Why three tables for three queries

Cassandra does not join and does not filter on arbitrary columns. A `WHERE` clause can only constrain columns that belong to the primary key, and only in the order the key declares them. There is no query planner to fall back on, so the table has to be shaped by the question before the question is ever asked.

That means the same data is written three times, once per access pattern, with each copy carrying every field its query needs to return. Storage is traded for the guarantee that each read hits a single partition.

### songplays_by_session_item

Artist, song title and length for a given session and position within that session.

```
PRIMARY KEY ((session_id), item_in_session)
```

`session_id` is the partition key, so all activity in one session lives together on one node. `item_in_session` is the clustering column and makes each play in that session addressable on its own. Columns: `session_id`, `item_in_session`, `artist_name`, `song_title`, `length`.

### songplays_by_user_session

Artist, song and the listener's full name for a given user and session, ordered by position in the session.

```
PRIMARY KEY ((user_id, session_id), item_in_session)
```

Both filter columns go into the partition key here, because the query always supplies both and there is no reason to spread the answer across partitions. `item_in_session` is the clustering column, which is what makes the `ORDER BY` in this query legal; Cassandra will only sort on clustering columns, never on a regular column. The notebook reads this one in descending order.

First and last name are copied into the row rather than looked up, since there is no user table to join against.

### users_by_song

Every user who has listened to a given song.

```
PRIMARY KEY ((song_title), user_id)
```

`song_title` partitions the data because that is what the query filters on. `user_id` is a clustering column, but it earns its place through uniqueness rather than ordering: without it, two different listeners who happen to share a first and last name would resolve to the same primary key, and the second insert would silently overwrite the first. Cassandra treats an insert on an existing key as an update, so a missing uniqueness column costs you rows with no error.

## Results

```
Artist: Faithless, Song: Music Matters (Mark Knight Dub), Length: 495.31

Artist: Lonnie Gordon, Song: Catch You Baby (Steve Pitron & Max Sanna Radio Edit), User: Sylvie Cruz
Artist: Sebastien Tellier, Song: Kilometer, User: Sylvie Cruz
Artist: Three Drives, Song: Greece 2000, User: Sylvie Cruz
Artist: Down To The Bone, Song: Keep On Keepin' On, User: Sylvie Cruz

User: Jacqueline Lynch
User: Tegan Levine
User: Sara Johnson
```

## Running it

You need a Cassandra instance reachable on `127.0.0.1`, Python 3 with `cassandra-driver`, and Jupyter. The notebook creates a keyspace named `udacity_project` using `SimpleStrategy` with a replication factor of 1, which is a single-node development setting and not something to carry into a real cluster.

Run the cells top to bottom. The preprocessing step regenerates `event_datafile_new.csv` in the working directory, though a copy is already committed if you want to skip straight to the Cassandra portion. All three tables are dropped in the last cells, so the notebook can be re-run from scratch without duplicating rows.

## Files

| Path | What it is |
|---|---|
| `Project_1B_ Project_Template.ipynb` | Preprocessing, table creation, inserts and queries |
| `event_data/` | 30 raw daily event logs |
| `event_datafile_new.csv` | Preprocessed output that the tables load from |
| `images/image_event_datafile_new.jpg` | Screenshot of the preprocessed file structure |

## Origin

Built on the Udacity Data Engineering Nanodegree Project 1B template, which supplies the raw event logs and the three questions. The table design, primary keys and queries are my own.