In Frappe, **Background Jobs** are used to run tasks that may take time, without making the user wait. These tasks run in the background while the app continues to work normally.

Examples:
- Sending emails
- Generating reports
- Importing large data
- Calling external APIs

---

### Why Background Jobs Are Important

- Keeps the app fast and responsive
- Avoids request timeout errors
- Handles long or heavy operations safely
- Allows tasks to run automatically

---

### What Is a Queue?

A **queue** is a list of jobs waiting to be processed.  
Frappe uses **Redis Queue (RQ)** to manage background jobs.

Common queues in Frappe:
- `short` – very quick tasks
- `default` – normal tasks (most common)
- `long` – heavy or slow tasks

---

### Simple Example: Enqueue a Job

Use `frappe.enqueue()` to run a function in the background.

```python
frappe.enqueue(
    method="my_app.tasks.send_email"
)
