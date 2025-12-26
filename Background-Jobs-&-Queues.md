## Background Jobs

In Frappe, Background Jobs are used to run tasks that may take time, without making the user wait.
These tasks run in the background while the app continues to work normally.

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

## Queue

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
```

This will run send_email() in the background using the default queue.

### Creating a Background Task

- Create a Python function for your job.

```python
# my_app/tasks.py

def send_email():
    print("Email sent in background")
```

### Choosing a Queue

- You can specify which queue to use:

```python
frappe.enqueue(
    method="my_app.tasks.send_email",
    queue="short"
)
```

---

### Use:

- short for quick jobs
- long for heavy jobs (reports, imports)
- Running Background Workers
- Background jobs are processed by workers.

### Start a worker using:

```bash
bench worker
```

---

### Run workers for all queues:

```bash
bench worker --queue short,default,long
```

### Scheduled Background Jobs

Frappe can run background jobs automatically at fixed times.

Enable the scheduler:

```bash
bench enable-scheduler
```

Define scheduled jobs in hooks.py:

```python
scheduler_events = {
    "daily": [
        "my_app.tasks.daily_task"
    ]
}
```

---

### Example Scheduled Task

```python
def daily_task():
    print("This runs every day")
```

---

### When Should You Use Background Jobs?

Use background jobs when:

- A task takes more than a few seconds

- You don’t need an immediate result

- The task runs automatically or repeatedly