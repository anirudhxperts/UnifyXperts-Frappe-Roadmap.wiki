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
Fields:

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

Fields:

* Min Work Hours

* Min Summary Length

* Auto Close After (Hours)
