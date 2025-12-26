# Frappe Roadmap

## Resource Links

| Resource (Title + Link) | What it contains |
|-------------------------|------------------|
| [Frappe Documentation](https://frappeframework.com/docs) | Official Frappe framework documentation, core concepts, APIs, and examples |
| [Frappe REST API Docs](https://frappeframework.com/docs/user/en/api/rest) | REST API endpoints, authentication, and integration examples |
| [Developer Cheat Sheet](https://github.com/frappe/frappe/wiki/Developer-Cheatsheet) | Quick reference for common Frappe patterns, commands, and shortcuts |
| [Frappe School](https://frappe.school) | Tutorials, courses, and hands-on learning for Frappe & ERPNext |
| [Frappe Forum](https://discuss.frappe.io) | Community discussions, solutions, best practices, and troubleshooting |
| [ERPNext Documentation](https://docs.erpnext.com) | ERPNext modules, workflows, configuration, and functional guides |
| [Frappe GitHub Repo](https://github.com/frappe/frappe) | Frappe framework source code, issues, pull requests, and examples |
| [ERPNext GitHub Repo](https://github.com/frappe/erpnext) | ERPNext source code, module structure, and real-world implementations |
| [Python API Script's](https://manual.buildwithhussain.com/cheatsheets/script-python-api/) | Python scripts available in Frappe |

---

## 🏗️ Frappe Architecture
![Frappe Architecture](https://docs.frappe.io/files/architecture.png)

### 1️⃣ Sites
**A site is an isolated environment that contains:**
- Its own database
- Its own configuration
- Its own users & data

**Examples:**
- `site1.local`
- `site2.local`

**Key Points:**
- One Frappe bench can host multiple sites
- Each site is independent
- Same app can run on multiple sites

---

### 2️⃣ Apps
**Apps contain custom business logic.**

**Common Apps:**
- `frappe` → Core framework (mandatory)
- `erpnext` → ERPNext features (optional)
- `custom_app` → Custom business logic

**What apps contain:**
- **DocTypes** → Database schema / tables
- **Server Scripts** → Backend logic
- **Client Scripts** → UI logic
- **Reports** → Dashboards & reports
- **Hooks** → App-level configuration
- **Patches** → Database / logic migrations
- **modules.txt** → App modules definition

**Note:**
- Never modify core apps directly (extend instead)

---

### 3️⃣ Web Request Flow (Node + Werkzeug)

#### 🔹 Node (Frontend Asset Server)
- Serves JS, CSS, and build assets
- Handles WebSocket (real-time updates)
- Used mainly for UI and realtime features

#### 🔹 Werkzeug (Python Web Server)
- Handles HTTP requests
- Executes Python code
- Processes API calls
- Connects to the database

---

### 4️⃣ Redis (Fast In-Memory Store)

Redis is used for speed and async operations.

**Redis is used for:**
- Background job queue
- Cache (DocType metadata, permissions)
- Session storage
- Real-time events

---

### 5️⃣ Background Jobs (Async Workers)

Some tasks should not block user requests.

**Examples:**
- Sending emails
- Large API integrations
- Report generation
- Data sync jobs

---

### 6️⃣ Python Virtual Environment

This is where all Python dependencies live.

**Includes:**
- Frappe framework
- ERPNext
- Custom apps
- External libraries

**Benefits:**
- Isolated dependencies
- No system-level conflicts
- Easier upgrades

---

### 7️⃣ Database (MariaDB / PostgreSQL)

Each site connects to one database.

**Stores:**
- DocType records
- Users
- Permissions
- Transactions
- Logs

### Simple Flow Diagram
<img width="687" height="1024" alt="image" src="https://github.com/user-attachments/assets/b54f7c3b-e30b-445c-87d7-d2273d3c050d" />

---

##  Server Scripts vs Client Scripts
### Server Script

Server Scripts run on the backend (server).
They are written in Python and handle business logic.

### Key Points
- Runs on the server
- Written in Python
- Has database access
- More secure

### Use Cases
- Validate data
- Create or update documents
- Run background or scheduled jobs

### Client Script

Client Scripts run in the browser.
They are written in JavaScript and handle UI behavior.

### Key Points
- Runs in the browser
- Written in JavaScript
- No direct database access
- Used for form interactions

### Use Cases
- Show or hide fields
- Auto-fill values
- Validate user input

### Comparison

| Feature | Server Script | Client Script |
|------|--------------|--------------|
| Runs On | Server | Browser |
| Language | Python | JavaScript |
| Database Access | Yes | No |
| Security        | High | Low |


---

## Hooks & Events

### Hooks

Hooks are configurations defined in the app’s `hooks.py` file.  
They tell Frappe **which function to run** and **when to run it**.

### Use Cases
- Execute custom logic on document events
- Run background or scheduled jobs
- Customize system behavior
- Override default Frappe functionality

## Events

Events are specific points in execution when hooks are triggered.

### Common Document Events
- `before_insert` – Before a document is created
- `after_insert` – After a document is created
- `before_save` – Before a document is saved
- `after_save` – After a document is saved
- `on_submit` – When a document is submitted
- `on_cancel` – When a document is cancelled
- `on_trash` – When a document is deleted


### Example

```python
# Document event hook
doc_events = {
    "Sales Order": {
        "on_submit": "your_app.events.sales_order.on_submit"
    }
}

# Scheduler event hook
scheduler_events = {
    "hourly": [
        "your_app.tasks.sync_data"
    ]
}




