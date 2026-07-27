# Contacts

## Create a New Contact
From the Contacts section, click "New Contact" to open a blank form with fields for first name, last name, email, phone, address (street, city, state, and ZIP), category, and notes. You need to fill in at least a first or last name — leaving both blank and clicking Save shows "Name is required" and keeps the form open so you can fix it. If you enter an email or phone number, it's checked for a valid format and any problem is flagged right next to that field.

The Category dropdown is optional and starts blank. OurCRM comes with six default categories — Past Client, Current Client, Prospect, Vendor, Referral Partner, and Other — and you can add your own; see [Contact Categories](#contact-categories) below.

Click Save once everything looks right and the form closes, taking you back to the contact list with your new contact now showing in it. If you change your mind, click Cancel instead — the form closes and nothing is saved. Contacts you create are stored securely and are still there the next time you open OurCRM.

A phone number isn't required — you can save a contact with just a name (handy for someone who only leaves an email, like a name collected at a showing sign-in sheet). If the phone number you do enter matches one already on file for a different contact, a warning appears asking you to confirm before saving. This catches accidental duplicate entries while still letting you save anyway for a legitimate case, like two contacts who share a phone number.

## View Contact List
The Contacts section shows all your contacts in a table with First Name, Last Name, Street Address, City, Email, Phone, Tags, and Category columns, sorted by last name alphabetically by default. If you haven't added any contacts yet, you'll see a "No contacts yet" message instead of an empty table, and the "New Contact" button at the bottom relabels itself to "Create Your First Contact" — it reverts to "New Contact" as soon as you add one.

Click any column header to sort by that column; click the same header again to reverse the order — clicking "Last Name" while it's already the sorted-ascending column (the default) flips it to descending, and clicking once more brings it back to ascending, the same way sorting works in a spreadsheet. Double-click any contact to open its details view. Whatever you last sorted by, and how far you'd scrolled, is remembered if you switch to another section and come back to Contacts.

## View Call List
Two toggle buttons above the contact table — "All Contacts" and "Call List" — switch between seeing everyone and seeing just the people you can actually call. The Call List view filters out any contact with no phone number on file, since there's nothing to dial for them; everything else about the table (columns, sorting, double-click for details) works the same in either view. Adding a new contact while viewing the Call List shows it right away if it has a phone number.

You can also jump straight into the Call List from the dashboard: click the "Call List" quick action there and it takes you to Contacts with the Call List toggle already active.

## View Contact Details
Double-clicking a contact in the list opens a details view listing everything on file for them — name, email, phone, full address (street, city, state, and ZIP), notes, tags, and category — with "Not provided" shown for anything left blank. Previous and Next buttons step through the contacts in the same order as the list; clicking Next past the last contact wraps around to the first, and clicking Previous from the first wraps to the last. Click "Back to List" or press Escape to return to the contact list, with the contact you were viewing still selected.

Edit, Delete, and Add Note buttons also appear on this screen. Add Note is still a placeholder — clicking it doesn't do anything yet. Edit and Delete are live; see below.

## Log a Call Outcome
A "Log Outcome" button on the contact details view lets you record what happened after calling someone. Click it, choose one of four outcomes — No Answer, Call Back, Became Client, or Not Interested — and confirm to save it with a timestamp. Every outcome you've ever logged for that contact stays visible in a call history list on their details view, so you can see the full sequence of past calls, not just the latest one.

Logging No Answer or Call Back updates that contact's row in the Call List view with two extra columns — Last Contacted and Last Outcome — so you can see at a glance who you've reached and who still needs a callback. These columns only appear in the Call List view; the All Contacts view stays as it was.

Logging Not Interested removes the contact from the Call List immediately — there's no point calling them again — though they still show up in the All Contacts view. Logging Became Client does the opposite: the contact's category automatically switches to "Current Client" and their name gets a ★ Client badge in the contact list, while they remain visible in the Call List. To see everyone you've converted, filter the contact list by the "Current Client" category (see [Contact Categories](#contact-categories) above).

## Set a Callback Timeframe
When you log a Call Back outcome, a second set of options appears in the same dialog asking when to call back — This Week, Next Week, In Two Weeks, or This Month. Pick one and confirm, and OurCRM works out the actual date range for you (for example, "This Month" covers today through the end of the current calendar month) and saves it along with the outcome.

Once a callback range is saved, that contact drops out of the Call List until the range actually starts — there's no point being reminded to call someone next week today. As soon as the start date arrives, they reappear automatically, so the Call List always reflects who you can usefully call right now. The Last Outcome column shows how soon the callback is due alongside the outcome, e.g. "Call Back — due in 2 days", so you can see at a glance when a callback is expected without opening the contact's details.

The Call List is sorted to put the most urgent callbacks first: overdue callbacks (past their due date) at the top, then callbacks due today, then callbacks due later this week, with everyone else after that. Within each group, contacts are sorted alphabetically by last name as usual.

## View Due Callbacks
A "Show only callbacks due this week" checkbox appears above the contact table whenever you're in the Call List view (it's hidden in All Contacts, since it only makes sense alongside callback tracking). It's unchecked by default, showing the full Call List as usual. Check it to narrow the list down to just what actually needs your attention right now: contacts with an overdue callback, a callback due today, or a callback due later this week. Everyone else — contacts with no callback set, or whose latest outcome wasn't Call Back — is hidden while the filter is on. Uncheck it to bring back the full Call List.

Overdue callbacks stand out even without the filter: their row gets a red tint and their name is marked with a ⚠ badge, so you can spot anyone who's fallen behind at a glance. The Last Outcome column shows exactly how overdue or how soon due each callback is — "3 days overdue," "due today," or "due in 2 days" — so you always know where you stand without doing the math yourself.

## Edit a Contact
Click Edit on a contact's details view to open the same form used for creating contacts, pre-populated with that contact's current data and titled "Edit Contact." Change any field and click Save — the same validation rules apply as when creating a contact (a name is required, email and phone are checked for valid format). Saving updates the contact and returns you to the details view with the new values showing immediately; clicking Cancel instead discards your changes and returns you to the details view with the original data untouched. Edits persist the next time you open OurCRM.

You can also jump straight to editing from the contact list itself: right-click a contact and choose Edit, or select it and press Ctrl+E (Cmd+E on macOS).

## Delete a Contact
Click Delete on a contact's details view to open a confirmation dialog naming the contact and warning that the action can't be undone. Confirming removes the contact from the database and takes you back to the contact list; clicking Cancel instead closes the dialog and leaves the contact untouched. Deletions persist the next time you open OurCRM.

You can also delete straight from the contact list: select a contact and press the Delete key, or right-click and choose Delete — the same confirmation dialog opens either way, over the list instead of the details view.

## Search Contacts
A search box sits above the contact list — type into it and the list filters with every keystroke. It matches against everything shown in the list columns: first name, last name, street address, city, email, phone, and tags, and it's case-insensitive with partial matching (searching "oak" finds "123 Oak St"). Press Ctrl+F (Cmd+F on macOS) from anywhere in the Contacts section to jump straight to the search box.

If nothing matches, you'll see "No contacts found" with a Clear Search button. Clearing the search box — by deleting your text or clicking that button — brings back the full contact list.

## Contact Categories
A category is a single classification per contact — different from tags, which are flexible and many-per-contact. Set it from a dropdown on the Create/Edit Contact form; it's optional and starts blank. OurCRM ships with six default categories: Past Client, Current Client, Prospect, Vendor, Referral Partner, and Other. A contact's category shows in its details view and in the Category column of the contact list.

A dropdown above the contact list filters by category — pick one to narrow the list down, or select "All Categories" to clear the filter.

Click "Manage Categories" (next to the category filter) to open a panel listing every category. Type a name and click Add to create a new one — it's immediately available on the Create/Edit Contact form and the filter dropdown. Select a category and click Rename to change its name; every contact assigned to it updates immediately to show the new name. Select a category and click Delete to remove it: if no contacts are assigned, it's removed right away; if contacts are assigned, you're asked to confirm moving them to "Other" or cancelling — nothing changes until you choose.
