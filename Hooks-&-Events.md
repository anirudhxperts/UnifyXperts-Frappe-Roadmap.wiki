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

