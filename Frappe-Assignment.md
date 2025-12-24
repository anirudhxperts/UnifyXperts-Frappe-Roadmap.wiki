# Smart Daily Update Tracker

## 🧩 PROBLEM STATEMENT
Build a system where employees submit Daily Work Updates, and the system:
Validates quality

* Auto-processes stale updates

* Tracks consistency

* Exposes clean APIs

* Generates insights

## 🏗️ CORE DocTypes

### 1️⃣ DocType: Daily Update (Transaction)
**Fields**:

* Update ID (Auto)

* Employee (Link: User)

* Date

* Work Summary (Text)

* Blockers (Text, Optional)

* Work Hours (Float)

* Status (Draft / Submitted / Auto-Closed)

* Quality Score (Int, Read Only)

* System Note (Read Only)

**Why this is easy**: Everyone understands daily updates.

### 2️⃣ DocType: Update Rule (Master)

**Fields**:

* Min Work Hours

* Min Summary Length

* Auto Close After (Hours)

## 🔹 TASK 1: Client Script (Very Easy Concept)

**Requirements**

**Default Date = Today**

**Warn if Work Hours < 6**

**Disable Status field for users**

**Live character count for Work Summary**

## 🔹 TASK 2: Server Logic (Intermediate)
**On** `before_submit`

* Validate:

   * Work Hours ≥ Min Work Hours

   * Work Summary length ≥ Min Summary Length

* If validation fails → block submission

**On** `after_submit`

* Calculate **Quality Score**

   * Based on hours + summary length

* Store System Note:

   * “Good update” / “Needs improvement”

## TASK 3: Auto Close (ASYNC but SIMPLE)
**Logic**

* Submitted updates not edited for X hours

* Should auto-close via background job

```python
frappe.enqueue("daily_updates.jobs.auto_close_updates")
```

## TASK 4: Data Integrity (Intermediate)
**Rules**

* One update per employee per date

* Users can only edit today’s update

* Yesterday’s updates are read-only

## Task 5: Report

**Script Report**: Daily Update Summary

Columns:
   * Employee

   * Total Updates

   * Avg Work Hours

   * Auto Closed Count

Filters:
   * Date Range
   * Employee

## Hooks (Optional Task)
Use hooks.py

  * On app install → Create default Update Rule