---
name: import-contacts
description: Add contacts or leads to WhatsInfinity from an Excel or CSV file, or a pasted list, into groups, with every column kept as custom fields and rows without a number handled. Use when the user wants to import, upload or bulk add contacts, customers or leads.
---

# Import contacts

1. **Read the whole file.** For Excel or CSV, read every sheet the user wants, find the header row, and map the columns: name, WhatsApp number, email, group. Every other column is extra data.
2. **Ask only what is missing:**
   - One group for everyone, or the file's own group column? Groups that don't exist are created.
   - Also open a lead for each person? In which stage? Use `list_pipeline_stages`; stages that start automations are not allowed here.
   - Tags, and the country code when numbers have none (default 91).
3. **Build the rows.** One contact per row:
   - `name`, plus `phone`, `email` and `group` when the row has them.
   - Every other non-empty column in `fields`, keyed by its header, e.g. `{"City": "Surat", "Budget": "50L"}`. Never drop a column: it is saved as a custom field.
   - A row with no number, or a number that looks wrong: send it anyway with `phone` empty or as written. It is saved without a number, tagged `no-number`, and an invalid number is kept in the field "Original number".
   - Skip only rows that have no name and no number.
4. **Batches of 200.** Send up to 200 rows per `preview_contact_import`. For more rows, run preview → confirm → import once per batch. For thousands of rows, or above the 1,000 new contacts a day limit, give the link from `get_contact_upload_link` instead.
5. **Show the preview:**
   - new, already saved, repeated, invalid and without number;
   - the new custom fields that will be created, and any `columns_not_saved`;
   - the groups, and the leads and their stage.
   Ask the user to confirm the number of new contacts.
6. **Import.** Only after a clear yes, call `run_contact_import` with that number. Then say:
   - nothing was sent to anyone, and contacts are opt-in pending;
   - contacts without a number need one before WhatsApp can reach them (filter the tag `no-number`);
   - the import can be undone for 24 hours with `undo_contact_import`.
7. **Privacy.** Never repeat phone numbers back to the user. Mention once that rows pasted or attached here pass through Claude; the upload link avoids that.
