# Frappe Print Format

Print Formats are not normal web pages.
They are rendered using HTML + Jinja and converted into PDF using wkhtmltopdf.

Because of this:

  * Modern CSS may not work properly

  * JavaScript is ignored

  * Responsive layouts can break in PDF

Follow link to get detailed tutorial for print format.
[Print Format Documentation](https://docs.frappe.io/erpnext/user/manual/en/records-print-format)



## Frappe supports **Bootstrap CSS** for Print Formats.

You can safely use:

  * Bootstrap table classes (table, table-bordered)

  * Text utilities (text-center, text-right)

  * Grid system (row, col-*) — use carefully

## Notes

###  1. Use Formatted Values for Date & Currency

Do NOT directly print date or currency fields.

Example:

```jinja
{{ doc.get_formatted("transaction_date") }}
{{ doc.get_formatted("grand_total") }}
```
Always use get_formatted() for:

* Dates

* Currency fields

* Float values shown to users


### 2. Use Translation Wrapper for Text

For translatable (multi-language) support, wrap static strings using _().

```jinja
<h3>{{ _("Sales Order") }}</h3>
```

Why?

* Enables language translation

* Required for multi-language ERPNext setups

* Makes print formats future-proof