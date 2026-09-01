# OurCRM Roadmap

OurCRM ships in milestones named for the capability set they deliver, not a version number. `python-semantic-release` assigns the actual version automatically from commit history, so milestone boundaries and version numbers are intentionally decoupled — see [#2](https://github.com/UnsophisticatedBadger/OurCRM/issues/2).

Story numbers below match the GitHub issue number and the corresponding `docs/NNN-*.md` file in the repository.

---

## Foundation — Complete
Developer infrastructure: the CI pipeline and automated release/versioning workflow. No user-facing surface — this milestone exists so every later one ships reliably.

| # | Story | Status |
|---|-------|--------|
| #1 | CI Pipeline | ✅ Done |
| #2 | Automated Release Pipeline | ✅ Done |

---

## Secure Shell — Complete
Authentication & Security (master password, recovery password, encrypted database, login/logout, auto-lock, password recovery and change) and the App Shell baseline (navigation, dashboard, settings). This is the first milestone with a running, securable application — see the [Authentication & Security](Authentication-and-Security) wiki page.

| # | Story | Status |
|---|-------|--------|
| #3 | Create Master Password | ✅ Done |
| #4 | Set Up Recovery Password | ✅ Done |
| #5 | Encrypt the Database | ✅ Done |
| #6 | Log In and Out | ✅ Done |
| #7 | Auto-Lock After Inactivity | ✅ Done |
| #8 | Change Master Password | ✅ Done |
| #9 | Password Recovery Flow | ✅ Done |
| #10 | Navigate Between Sections | ✅ Done |
| #11 | Open the Settings Window | ✅ Done |
| #12 | Configure General Settings | ✅ Done |
| #13 | Configure Security Settings | ✅ Done |
| #14 | Home Dashboard | ✅ Done |
| #15 | Dashboard Quick Actions Navigation | ✅ Done |

---

## MVP
Contacts, Leads, MLS Integration (HAR MLS), Telephony (Google Voice click-to-call), the infrastructure needed to run reliably day to day (logging, update checks, database indexing, installers), and the core dashboard/shell essentials (stats, today's schedule, recent activity, security event logging, in-app help, font size, adaptive window layout, pagination). This is the first milestone an agent could use for real work.

| # | Story | Status |
|---|-------|--------|
| #56 | Create A New Contact | ✅ Done |
| #57 | View Contact List | ✅ Done |
| #58 | View Contact Details | ✅ Done |
| #59 | Edit A Contact | ✅ Done |
| #60 | Delete A Contact | ✅ Done |
| #64 | Search Contacts | ✅ Done |
| #43 | Manually Add Contact To Call List | ✅ Done |
| #44 | View Call List | ✅ Done |
| #89 | Contact Categories | ✅ Done |
| #45 | Log Call Outcome | ✅ Done |
| #46 | Set Callback Timeframe | ✅ Done |
| #47 | View Due Callbacks | ✅ Done |
| #49 | Configure MLS Credentials | ✅ Done |
| #51 | Search HAR MLS Listings | 📋 Planned |
| #52 | View HAR Listing Details | 📋 Planned |
| #53 | Add Property Owner To Call List From MLS | 📋 Planned |
| #54 | Google Voice Click-to-Call | 📋 Planned |
| #78 | Fetch HAR MLS Listings | 📋 Planned |
| #70 | Create A New Lead | ✅ Done |
| #71 | View Lead List | 📋 Planned |
| #72 | Edit A Lead | 📋 Planned |
| #73 | Move Lead Through Pipeline | 📋 Planned |
| #74 | View Sales Pipeline | 📋 Planned |
| #75 | Mark Lead As Converted | 📋 Planned |
| #50 | Windows Installer | 📋 Planned |
| #55 | MacOS Build On Tag | 📋 Planned |
| #20 | Dashboard Stats Widget | 📋 Planned |
| #21 | Dashboard Today's Schedule Widget | 📋 Planned |
| #22 | Dashboard Recent Activity Widget | 📋 Planned |
| #23 | Security Event Logging | 📋 Planned |
| #24 | In-App Help | 📋 Planned |
| #31 | Font Size Adjustment | 📋 Planned |
| #35 | Resizable And Adaptive Window Layout | 📋 Planned |
| #36 | Pagination For Large Lists | 📋 Planned |

---

## Extended CRM
Properties, Transactions, Calendar & Showings, and Tasks — rounding the app out into a full pipeline from lead to closing. Also everything else that makes this a complete, trustworthy CRM beyond the initial call-list loop: full/cross-section search, contact tags/documents/notes, data safety (backup/restore, CSV import), lead/conversion reporting, showing/lead notifications, and warning before discarding unsaved changes.

| # | Story | Status |
|---|-------|--------|
| #158 | Create Manual Backup | 📋 Planned |
| #159 | Restore From Backup | 📋 Planned |
| #160 | Scheduled Automatic Backups | 📋 Planned |
| #163 | Import Contacts From CSV | 📋 Planned |
| #164 | Import Leads From CSV | 📋 Planned |
| #166 | Export Contacts To CSV | 📋 Planned |
| #153 | Desktop Notifications For New Leads | 📋 Planned |
| #154 | In-App Notifications | 📋 Planned |
| #61 | Add Notes To A Contact | 📋 Planned |
| #66 | Upload Document To Contact | 📋 Planned |
| #67 | View Contact Documents | 📋 Planned |
| #68 | Download Document | 📋 Planned |
| #69 | Delete Document | 📋 Planned |
| #16 | Search Contacts Globally | 📋 Planned |
| #62 | Tag Contacts | 📋 Planned |
| #63 | Filter Contacts By Tags | 📋 Planned |
| #65 | Search Contacts Across All Fields | 📋 Planned |
| #90 | Edit And Delete Contact Notes | 📋 Planned |
| #79 | Import HAR Listing As Property | 📋 Planned |
| #96 | Update Lead Status From Showing Outcome | 📋 Planned |
| #98 | Bulk Import MLS Listings As Properties | 📋 Planned |
| #99 | Re-Sync Property From MLS | 📋 Planned |
| #104 | Create A New Property Listing | 📋 Planned |
| #105 | View Property List | 📋 Planned |
| #106 | View Property Details | 📋 Planned |
| #107 | Edit A Property | 📋 Planned |
| #108 | Change Property Status From The List | 📋 Planned |
| #109 | Add Photos To A Property | 📋 Planned |
| #110 | Mark Property As Sold | 📋 Planned |
| #111 | Create A New Transaction | 📋 Planned |
| #112 | View Transaction List | 📋 Planned |
| #113 | View Transaction Details | 📋 Planned |
| #114 | Change Transaction Status | 📋 Planned |
| #115 | Record Closing Date | 📋 Planned |
| #116 | Add Transaction Notes | 📋 Planned |
| #117 | Cancel A Transaction | 📋 Planned |
| #118 | View Closed Transactions | 📋 Planned |
| #120 | View Calendar | 📋 Planned |
| #121 | Create A Calendar Event | 📋 Planned |
| #122 | Schedule A Showing | 📋 Planned |
| #123 | View Upcoming Showings | 📋 Planned |
| #124 | Mark Showing As Completed | 📋 Planned |
| #125 | Add Notes To A Showing | 📋 Planned |
| #126 | Edit Calendar Event | 📋 Planned |
| #127 | Delete Calendar Event | 📋 Planned |
| #128 | Create A Task | 📋 Planned |
| #129 | View Task List | 📋 Planned |
| #130 | Mark Task Complete | 📋 Planned |
| #132 | Set Task Due Date And Reminder | 📋 Planned |
| #133 | View Overdue Tasks | 📋 Planned |
| #134 | View Today's Tasks | 📋 Planned |
| #135 | Edit A Task | 📋 Planned |
| #136 | Delete A Task | 📋 Planned |
| #139 | Commission Report | 📋 Planned |
| #149 | Detect Overlapping Showings | 📋 Planned |
| #151 | Create Follow-Up Task After Completing A Showing | 📋 Planned |
| #156 | Notification For Showing Reminders | 📋 Planned |
| #17 | Search Across All Sections | 📋 Planned |
| #18 | Quick Actions In Global Search | 📋 Planned |
| #19 | Recent Searches And Quick Access | 📋 Planned |
| #91 | Lead Activity History | 📋 Planned |
| #76 | View Converted Leads | 📋 Planned |
| #77 | Track Conversion Rate | 📋 Planned |
| #80 | View Error Logs | 📋 Planned |
| #81 | Report Bug With Error Logs | 📋 Planned |
| #84 | Export Logs For Support | 📋 Planned |
| #87 | Check For And Install Application Updates | 📋 Planned |
| #92 | Database Indexing For Performance | 📋 Planned |
| #95 | Lead Conversion Report | 📋 Planned |
| #119 | View Closed Transactions Report | 📋 Planned |
| #131 | Change Task Priority | 📋 Planned |
| #137 | Edit And Delete Transaction Notes | 📋 Planned |
| #138 | Past Showings View | 📋 Planned |
| #140 | Sync With Google Calendar | 📋 Planned |
| #141 | Sync With Outlook Calendar | 📋 Planned |
| #142 | Export Calendar As ICal File | 📋 Planned |
| #143 | Time Zone Support For Calendar Events | 📋 Planned |
| #210 | Coordinate Scheduling Across Client Time Zones | 📋 Planned |
| #144 | Resolve Calendar Sync Conflict | 📋 Planned |
| #145 | Choose Which Calendar To Sync | 📋 Planned |
| #146 | Sync Multiple Calendar Accounts | 📋 Planned |
| #147 | Filter ICal Export By Event Type | 📋 Planned |
| #148 | Manage Multiple ICal Export Profiles | 📋 Planned |
| #150 | Drag-and-Drop Event Rescheduling | 📋 Planned |
| #152 | Bulk Task Operations | 📋 Planned |
| #26 | Warn Before Discarding Unsaved Changes | 📋 Planned |

---

## Production
Refinements beyond the essentials: advanced notification preferences, import/export polish (VCard, Excel, field mappings, backup history), application logging and update management, Contact Categories, MLS listing polish (photo lightbox, map view), cosmetic/accessibility/platform extras (accent color, language, currency, plugins, fuzzy/advanced search), the standalone Notes feature, Email integration, Telephony extensions, and AI Features (lead qualification, AI drafting, natural-language search), plus auto-generated PDF documentation — hardening the app for reliable daily production use. Ongoing bug fixing across all shipped capabilities is part of this milestone as issues surface.

| # | Story | Status |
|---|-------|--------|
| #155 | Notification Preferences | 📋 Planned |
| #161 | Handle Duplicate Contacts During Import | 📋 Planned |
| #162 | Import Contacts From VCard | 📋 Planned |
| #165 | Export Contacts To VCard | 📋 Planned |
| #167 | PDF Manual Auto-generation | 📋 Planned |
| #168 | Advanced Notification Preferences | 📋 Planned |
| #169 | View Backup History | 📋 Planned |
| #170 | Import Contacts From Excel | 📋 Planned |
| #171 | Save Field Mappings For Import | 📋 Planned |
| #172 | Export To JSON (Full Backup) | 📋 Planned |
| #173 | Export Selected Or Filtered Contacts | 📋 Planned |
| #174 | Navigate From Notification To Related Record | 📋 Planned |
| #82 | Configure Log Level | 📋 Planned |
| #83 | Clear Old Logs | 📋 Planned |
| #85 | Log File Management | 📋 Planned |
| #86 | Log Statistics | 📋 Planned |
| #93 | Auto-Install Updates | 📋 Planned |
| #94 | Roll Back A Failed Update | 📋 Planned |
| #97 | Save Search Criteria For Leads And Properties | 📋 Planned |
| #100 | MLS Listing Photo Lightbox | 📋 Planned |
| #101 | Map View For MLS Listing | 📋 Planned |
| #103 | Linux Build On Tag | 📋 Planned |
| #25 | Save Search Criteria | 📋 Planned |
| #27 | Fuzzy Search | 📋 Planned |
| #28 | Search Operators | 📋 Planned |
| #29 | Advanced Search Filters | 📋 Planned |
| #30 | Custom Accent Color | 📋 Planned |
| #32 | Additional Language Support | 📋 Planned |
| #33 | Currency Format By Locale | 📋 Planned |
| #34 | Plugin Installation And Management | 📋 Planned |
| #37 | Record Prices In Multiple Currencies | 📋 Planned |
| #38 | Create A Standalone Note | 📋 Planned |
| #39 | View Notes List | 📋 Planned |
| #40 | Search Notes | 📋 Planned |
| #41 | Rich Text And Tags In Notes | 📋 Planned |
| #42 | View Notes Linked To A Record | 📋 Planned |
| #102 | Twilio Calling Integration | 📋 Planned |
| #157 | Notification For Email Received | 📋 Planned |
| #175 | Configure Email Settings | 📋 Planned |
| #176 | Send Email To Contact | 📋 Planned |
| #177 | Use Email Templates | 📋 Planned |
| #178 | View Email History In Contact Timeline | 📋 Planned |
| #180 | Attach Contact Documents To Email | 📋 Planned |
| #181 | Configure AI Settings | 📋 Planned |
| #182 | Qualify A Lead With AI | 📋 Planned |
| #183 | View AI Qualification Results | 📋 Planned |
| #184 | Override AI Qualification | 📋 Planned |
| #185 | View Qualification History | 📋 Planned |
| #186 | View AI Usage Statistics | 📋 Planned |
| #187 | Connect Gmail Via OAuth | 📋 Planned |
| #188 | Connect Outlook Via OAuth | 📋 Planned |
| #189 | Email Inbox Sync | 📋 Planned |
| #190 | Connect Multiple Email Accounts | 📋 Planned |
| #191 | Choose Folder For Sent Emails | 📋 Planned |
| #192 | View Email Threads | 📋 Planned |
| #193 | View Emails From Unknown Contacts | 📋 Planned |
| #194 | Connect Other Email Providers Via IMAP | 📋 Planned |
| #195 | HTML Rich-Text Email Composing | 📋 Planned |
| #196 | Share MLS Listing With Buyer | 📋 Planned |
| #197 | Draft Email With AI | 📋 Planned |
| #198 | AI Lead Summary | 📋 Planned |
| #199 | Generate Property Description With AI | 📋 Planned |
| #200 | Analyse Document With AI | 📋 Planned |
| #201 | Search With Natural Language | 📋 Planned |
| #202 | Reply To Email With AI Draft | 📋 Planned |
| #203 | Save AI Lead Summary To Lead Record | 📋 Planned |
| #204 | Custom AI Email Tones | 📋 Planned |
| #205 | AI Lead Preferences Panel | 📋 Planned |
| #212 | Configure Week Start Day | 📋 Planned (deprioritized to last, pending backlog review) |

---

*This roadmap is updated as stories are written and milestones are completed. For full acceptance criteria on any story, see the corresponding `docs/NNN-*.md` file in the repository.*
