---
name: import-contacts
description: Add contacts to WhatsInfinity safely from a list or a file. Use when the user wants to import or bulk add contacts or customers.
---

# Import contacts

1. For a CSV or Excel file, or more than 200 rows, give the link from `get_contact_upload_link` and stop. The file then goes straight to WhatsInfinity.
2. For a short list, call `preview_contact_import`.
3. Show the counts (new, already saved, repeated, invalid) and the rows with problems. Ask the user to confirm the number of new contacts.
4. Only after a clear yes, call `run_contact_import` with that number.
5. Say that new contacts are saved as opt-in pending, nothing was sent to them, and the import can be undone for 24 hours.
6. Do not repeat phone numbers back to the user.
