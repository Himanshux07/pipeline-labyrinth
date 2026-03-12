# MongoDB Aggregation

> A pipeline system used to **transform and analyze data** in MongoDB collections.

---

## Table of Contents

1. [What is Aggregation?](#1-what-is-aggregation)
2. [Aggregation Pipeline](#2-aggregation-pipeline)
3. [Sample Collection](#3-sample-collection)
4. [Pipeline Stages](#4-pipeline-stages)
   - [$match — Filter](#-match--filter)
   - [$group — Group](#-group--group)
   - [$sort — Sort](#-sort--sort)
   - [$project — Select Fields](#-project--select-fields)
   - [$limit — Limit Results](#-limit--limit-results)
   - [$lookup — Join Collections](#-lookup--join-collections)
5. [Multi-Stage Pipeline Example](#5-multi-stage-pipeline-example)
6. [Using Aggregation in Node.js (Mongoose)](#6-using-aggregation-in-nodejs-mongoose)
7. [Real-World Use Cases](#7-real-world-use-cases)
8. [Quick Reference](#8-quick-reference)

---

## 1. What is Aggregation?

Aggregation processes multiple documents and transforms them to produce calculated results.

Think of it as an **advanced query system** that can:

- Filter data
- Group data
- Calculate totals
- Join collections
- Reshape documents

---

## 2. Aggregation Pipeline

MongoDB processes data **step by step** — each step is called a **stage**.

```
Collection
    ↓
 $match        ← filter documents
    ↓
 $group        ← group & calculate
    ↓
 $sort         ← sort results
    ↓
 Result
```

**Syntax:**

```js
db.collection.aggregate([
  { stage1 },
  { stage2 },
  { stage3 }
])
```

Each stage transforms the data and passes it to the next stage.

---

## 3. Sample Collection

The following `users` collection is used throughout the examples:

```json
[
  { "name": "Himanshu", "age": 21, "country": "India" },
  { "name": "Rahul",    "age": 25, "country": "India" },
  { "name": "John",     "age": 30, "country": "USA"   },
  { "name": "Alice",    "age": 27, "country": "USA"   }
]
```

---

## 4. Pipeline Stages

### `$match` — Filter

Works like a `WHERE` clause in SQL.

**Example:** Find users from India.

```js
db.users.aggregate([
  { $match: { country: "India" } }
])
```

**Result:**

```json
[
  { "name": "Himanshu", "age": 21, "country": "India" },
  { "name": "Rahul",    "age": 25, "country": "India" }
]
```

---

### `$group` — Group

Combines documents based on a field and applies accumulator operators.

**Example:** Count users by country.

```js
db.users.aggregate([
  {
    $group: {
      _id: "$country",
      totalUsers: { $sum: 1 }
    }
  }
])
```

**Result:**

```json
[
  { "_id": "India", "totalUsers": 2 },
  { "_id": "USA",   "totalUsers": 2 }
]
```

| Key | Description |
|-----|-------------|
| `_id` | Field to group by |
| `$sum` | Accumulator operator |

---

### `$sort` — Sort

Sorts the documents in the pipeline.

```js
db.users.aggregate([
  { $sort: { age: -1 } }
])
```

| Value | Order |
|-------|-------|
| `1`   | Ascending  |
| `-1`  | Descending |

---

### `$project` — Select Fields

Controls which fields appear in the output — similar to `SELECT` in SQL.

```js
db.users.aggregate([
  {
    $project: {
      name: 1,
      age:  1,
      _id:  0
    }
  }
])
```

**Result:**

```json
[
  { "name": "Himanshu", "age": 21 },
  { "name": "Rahul",    "age": 25 },
  { "name": "John",     "age": 30 },
  { "name": "Alice",    "age": 27 }
]
```

| Value | Meaning |
|-------|---------|
| `1`   | Include field |
| `0`   | Exclude field |

---

### `$limit` — Limit Results

Restricts the number of documents passed to the next stage.

```js
db.users.aggregate([
  { $limit: 2 }
])
```

Returns only the first **2 documents**.

---

### `$lookup` — Join Collections

Performs a left outer join with another collection — similar to `JOIN` in SQL.

**Collections:**

```json
// users
{ "_id": 1, "name": "Himanshu" }

// orders
{ "userId": 1, "product": "Laptop" }
```

**Aggregation:**

```js
db.users.aggregate([
  {
    $lookup: {
      from:         "orders",
      localField:   "_id",
      foreignField: "userId",
      as:           "orders"
    }
  }
])
```

**Result:**

```json
{
  "_id": 1,
  "name": "Himanshu",
  "orders": [
    { "product": "Laptop" }
  ]
}
```

---

## 5. Multi-Stage Pipeline Example

**Goal:** Find the average age of users from India.

```js
db.users.aggregate([
  { $match: { country: "India" } },
  {
    $group: {
      _id: null,
      avgAge: { $avg: "$age" }
    }
  }
])
```

**Result:**

```json
{ "avgAge": 23 }
```

---

## 6. Using Aggregation in Node.js (Mongoose)

```js
const result = await User.aggregate([
  { $match: { country: "India" } },
  {
    $group: {
      _id: "$country",
      totalUsers: { $sum: 1 }
    }
  }
])
```

---

## 7. Real-World Use Cases

Aggregation is widely used in backend applications for:

| Use Case | Example |
|----------|---------|
| Analytics | Page views per day |
| Dashboards | Active users count |
| Reports | Monthly revenue totals |
| Statistics | Average order value |
| Complex queries | Top 10 best-selling products |

---

## 8. Quick Reference

| Stage | Purpose |
|-------|---------|
| `$match` | Filter documents |
| `$group` | Group & aggregate documents |
| `$project` | Reshape / select fields |
| `$sort` | Sort documents |
| `$limit` | Limit number of results |
| `$lookup` | Join with another collection |

---

> **Mental Model:** Aggregation is like a data processing assembly line — documents flow through each stage and come out transformed.
