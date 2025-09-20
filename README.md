# 🎧 Cassandra Data Modeling – Music Streaming App

This project demonstrates how to design and implement a NoSQL data model in **Apache Cassandra** to support specific analytical queries on user activity from a music streaming app.

> ✅ Built as part of the **Data Engineering Nanodegree**  
> ✅ Focused on **query-first design** for Apache Cassandra

---

## 📁 Files in this Repo

| File                          | Description                                      |
|-------------------------------|--------------------------------------------------|
| `Project_1B_Project_Template.ipynb` | Main notebook: create tables, insert data, run queries |
| `event_datafile_new.csv`      | Pre-processed event logs used as the data source |
| `README.md`                   | Project overview and instructions |

---

## 🎯 Project Objective

Given a denormalized CSV file containing logs of music events, the task was to:

1. **Design 3 Cassandra tables**, each optimized for a specific query
2. Insert data into each table using Python + Cassandra driver
3. Run targeted `SELECT` queries efficiently
4. Follow **Cassandra best practices**:
   - Query-first modeling
   - Explicit primary keys
   - Clustering columns for sort order
   - Avoiding `SELECT *`

---

## 🧪 Technologies Used

- Python 3
- Apache Cassandra (`cassandra-driver`)
- Jupyter Notebook
- CSV File Handling (`csv.reader`)

---

## 🔍 Query Summary + Table Design

### 🔹 Query 1  
**Q:** Get artist, song title, and song length for a given `session_id` and `item_in_session`  
📄 Table: `songplays_by_session_item`  
🔑 PK: `((session_id), item_in_session)`

### 🔹 Query 2  
**Q:** Get artist, song, and user full name for a given `user_id` and `session_id`, sorted by `item_in_session`  
📄 Table: `songplays_by_user_session`  
🔑 PK: `((user_id, session_id), item_in_session)`

### 🔹 Query 3  
**Q:** Get all users (first and last name) who listened to a given song  
📄 Table: `users_by_song`  
🔑 PK: `((song_title), user_id)`

---

## 🧠 Best Practices Followed

- ✅ Partition and clustering columns listed **first** in `CREATE TABLE` and `INSERT`
- ✅ Used **`IF NOT EXISTS`** for safe table creation
- ✅ Only selected necessary fields (no `SELECT *`)
- ✅ Tables dropped at the end to avoid duplication

---

## 📸 Sample Output

```text
Artist: Faithless, Song: Music Matters (Mark Knight Dub), Length: 495.31
Artist: Down To The Bone, Song: Keep On Keepin' On, User: Sylvie Cruz
User: Jacqueline Lynch
User: Tegan Levine
User: Sara Johnson

