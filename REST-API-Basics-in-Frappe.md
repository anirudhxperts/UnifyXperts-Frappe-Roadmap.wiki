# REST API Basics in Frappe

This document explains **REST API basics in Frappe** in a **simple, minimal, and practical way**.  
---


## 1. What is REST API in Frappe?

REST API in Frappe allows **external systems (frontend apps, mobile apps, third-party services)** to communicate with Frappe/ERPNext using **HTTP requests**.

You can:
- Read data (GET)
- Create data (POST)
- Update data (PUT)
- Delete data (DELETE)

Frappe provides **built-in REST APIs** and also allows you to **create custom APIs**.

---


## 2. API Base URL

[https://your-site.com/api/](https://your-site.com/api/)

All Frappe APIs start with `/api/`.

---

## 3. Types of REST APIs in Frappe

### A. Built-in Resource API

Used to perform CRUD operations on DocTypes.

`/api/resource/<Doctype>`

Examples:
- `/api/resource/Customer`
- `/api/resource/Sales Order/SO-0001`

---

### B. Method API (Custom APIs)

Used to call **custom Python methods**.

---

## 4. Authentication Methods

Here is documentation link to follow authentication method in frappe.

[Authentication and CRUD](https://docs.frappe.io/framework/user/en/api/rest)

---

## 5. HTTP Methods Used

|Method | Purpose
-- | --
GET | Fetch data
POST | Create data
PUT | Update data
DELETE | Delete data

---

## 6. Using Resource API (CRUD Examples)

A. Fetch List of Records

```bash
GET /api/resource/Item
```
Optional parameters:

```bash
?fields=["name","item_name"]
&limit_page_length=10
```

B. Fetch Single Record

```bash
GET /api/resource/Item/ITEM-0001
```

C. Create a Record

```bash
POST /api/resource/Customer
```

```json
{
  "customer_name": "Test Customer",
  "customer_type": "Company"
}
```

D. Update a Record

```bash
PUT /api/resource/Customer/CUST-0001
```

```json
{
  "customer_name": "Updated Name"
}
```

E. Delete a Record

```bash
DELETE /api/resource/Customer/CUST-0001
```

---

## 7. Creating Custom REST APIs

### Step 1: Create Python Method

```python
import frappe

@frappe.whitelist()
def get_customer_list():
    return frappe.get_all(
        "Customer",
        fields=["name", "customer_name"]
    )
```

### Step 2: API URL

```bash
GET /api/method/your_app.api.get_customer_list
```

## 8. Allow Guest Access

```python
@frappe.whitelist(allow_guest=True)
def public_api():
    return "Hello"
```
⚠️ Use carefully. Guest APIs bypass authentication.

By default, **all Frappe APIs require authentication**.  
This means the user must be logged in or use an API token.

Sometimes, you may want to expose an API **without login**, for example:
- Public website data
- Third-party callbacks (webhooks)

For such cases, Frappe provides **Guest Access**.

--- 

### What is `allow_guest`?

`allow_guest=True` allows **unauthenticated (public) users** to call the API.

```python
@frappe.whitelist(allow_guest=True)
def public_api():
    return "Hello"
```

This API can be accessed by anyone, even without login:

```bash
GET /api/method/your_app.api.public_api
```

### Why Do We Need allow_guest?

Without allow_guest=True, Frappe will return:

```bash
403 Not Permitted
```
---

## 10. Permissions & Security

* Resource API follows DocType permissions

* Method API follows User permissions

* Use permission checks if needed

Example:

```python
frappe.has_permission("Sales Order", "read")
```
---

## 11. Error Handling
```python
frappe.throw("Something went wrong")
```
---

## 12 Best Practices

* Prefer Token Authentication

* Validate input data

* Avoid allow_guest=True unless required

* Use background jobs for heavy operations

* Log API errors properly

