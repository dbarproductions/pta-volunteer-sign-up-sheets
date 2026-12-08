# Volunteer Sign Up Sheets

A powerful WordPress plugin for managing volunteer sign-ups for events, activities, and ongoing committees. An alternative to services like SignUpGenius that keeps your data on your own site.

[![License: GPL v2](https://img.shields.io/badge/License-GPL%20v2-blue.svg)](https://www.gnu.org/licenses/gpl-2.0)
[![WordPress](https://img.shields.io/badge/WordPress-6.0%2B-blue.svg)](https://wordpress.org/)
[![PHP](https://img.shields.io/badge/PHP-7.4%2B-purple.svg)](https://php.net/)

## Important: Getting the Plugin

This plugin uses a licensing system for automatic updates. While the plugin is **free**, you should obtain it from the official site to get a license key for automatic updates:

**[Download from Stephen Sherrard Plugins](https://stephensherrardplugins.com/plugins/pta-volunteer-sign-up-sheets/)**

If you already have a license for the Complete Bundle, you can use that license to activate this plugin.

### Downloading from GitHub

If you download a release directly from GitHub, be aware that **GitHub automatically adds the version number to the folder name** in the zip file (e.g., `pta-volunteer-sign-up-sheets-6.0.0`).

WordPress requires the plugin folder to be named exactly `pta-volunteer-sign-up-sheets` for proper operation and updates. If you install the GitHub zip directly, it will appear as a separate plugin installation.

**To fix this:**
1. Extract the zip file
2. Rename the folder from `pta-volunteer-sign-up-sheets-X.X.X` to `pta-volunteer-sign-up-sheets`
3. Upload to your `wp-content/plugins/` directory

## Features

### Core Functionality
- **Four Event Types:** Single, Recurring, Multi-Day, and Ongoing events
- **Task Management:** Create multiple tasks per event with quantities, time slots, and descriptions
- **Privacy Protection:** Volunteer contact info hidden from public view
- **Spam Prevention:** Hidden honeypot field blocks automated signups
- **GDPR Compliance:** Integrates with WordPress privacy export/erasure tools

### Version 6.0 Highlights
- **Author System:** Delegate sheet management to committee chairs or event coordinators with a new "Signup Sheet Author" role
- **Email Template Management:** Create, edit, and assign custom email templates at the sheet or task level
- **Modern Task Editor:** Redesigned modal-based interface for easier task management
- **Task Copying:** Quickly reuse common tasks across multiple events
- **Author Filtering:** Display sheets by specific authors using shortcode/block parameters

### Display Options
- Gutenberg blocks and shortcodes for flexible placement
- Upcoming Events widget/block for sidebars
- User Signups List to show logged-in users their commitments
- Tables or div-based layouts with optional mobile CSS
- Full CSS customization support

### Email System
- Confirmation emails for signups
- Two configurable reminder emails per sheet
- Reschedule notifications
- Clear/cancellation confirmations
- Validation emails for non-WordPress users
- HTML or plain text format
- Template tags for dynamic content

### Admin Features
- DataTables interface with sorting, filtering, and search
- Export to Excel, CSV, PDF, or Print
- Bulk operations (trash, delete, restore, toggle visibility)
- Move signups between sheets/tasks/dates
- Live search to sign up volunteers by admin
- CRON management page with log viewing

### Validation System (v5.0+)
- Allow signups without WordPress accounts
- Email-based validation codes
- Validated users can view and clear their own signups
- Auto-cleanup of unvalidated signups

## Available Extensions

Extend functionality with official add-ons:

| Extension | Description |
|-----------|-------------|
| [Calendar Display](https://stephensherrardplugins.com/plugins/pta-volunteer-sign-up-sheets-calendar-display/) | Display events in calendar format |
| [Custom Fields](https://stephensherrardplugins.com/plugins/pta-volunteer-sign-up-sheets-custom-fields/) | Add custom fields to sheets, tasks, or signup forms |
| [Customizer](https://stephensherrardplugins.com/plugins/pta-volunteer-sign-up-sheets-customizer/) | Customize text, styling, and layout templates |
| [Groups](https://stephensherrardplugins.com/plugins/pta-volunteer-sign-up-sheet-groups/) | Organize sheets by categories/groups |
| [Waitlists](https://stephensherrardplugins.com/plugins/volunteer-sign-up-sheets-waitlists/) | Automatic waitlist management |
| [Mailchimp](https://stephensherrardplugins.com/plugins/volunteer-sign-up-sheets-mailchimp/) | Mailing list opt-in integration |
| [Automated Emails](https://stephensherrardplugins.com/plugins/volunteer-sign-up-sheets-automated-and-conditional-emails/) | Triggered and conditional email campaigns |

## Installation

### From the Official Site (Recommended)
1. "Purchase" the free plugin from [stephensherrardplugins.com](https://stephensherrardplugins.com/plugins/pta-volunteer-sign-up-sheets/)
2. Download the zip file
3. Upload via WordPress Admin > Plugins > Add New > Upload Plugin
4. Activate and enter your license key for automatic updates

### Manual Installation
1. Download/clone this repository
2. Ensure the folder is named `pta-volunteer-sign-up-sheets`
3. Upload to `wp-content/plugins/`
4. Activate via the WordPress Plugins page

## Quick Start

1. **Create a page** for your signup sheets
2. **Add the block or shortcode:** Use the "Sign Up Sheets" block or `[pta_sign_up_sheet]`
3. **Create your first sheet:** Go to Volunteer Sign-Up Sheets > Add New in WordPress admin
4. **Configure settings:** Set up email templates, permissions, and display options

For detailed instructions, see the [full documentation](https://stephensherrardplugins.com/docs/pta-volunteer-sign-up-sheets-documentation/).

## Requirements

- WordPress 6.0 or higher
- PHP 7.4 or higher

## Contributing

Contributions are welcome! This plugin has been serving the volunteer community since 2013 and continues to evolve.

### How to Contribute

1. **Fork** the repository
2. **Create a feature branch:** `git checkout -b feature/my-new-feature`
3. **Follow WordPress Coding Standards**
4. **Test thoroughly** with the latest WordPress and PHP versions
5. **Commit your changes:** `git commit -am 'Add new feature'`
6. **Push to your fork:** `git push origin feature/my-new-feature`
7. **Submit a Pull Request**

### Development Notes

- The `feature/base-object-class` branch contains the V6 architecture refactor
- Check the `Development Notes/` folder for architectural decisions
- Use the `pta_sus_` prefix for all hooks and filters

### Reporting Issues

- **Bugs:** Open an issue with steps to reproduce
- **Feature Requests:** Submit via the [feature request forum](https://stephensherrardplugins.com/support/forum/feature-requests/pta-volunteer-sign-up-sheet-feature-requests/)
- **Security Issues:** Please report privately via the contact form on the website

## Documentation

- [Full Documentation](https://stephensherrardplugins.com/docs/pta-volunteer-sign-up-sheets-documentation/)
- [Support Forums](https://stephensherrardplugins.com/support/)

## Changelog
### 6.7.4
- Security: Fixed a broken access control issue in the public signup form. The form's hidden user ID could be changed by the person submitting it, so a visitor who was not logged in could attach a signup to another user's account and fill in that user's empty first name, last name and phone fields. A submitted user ID is now only accepted from users who can sign up other people (live search), and signup form data is only saved to a user's profile for the logged-in user's own account or an account the current user is allowed to edit. Thanks to Wordfence and the researcher who responsibly reported this issue.
- New filter: `pta_sus_can_update_user_meta` - controls whether signup form data may be saved to a user's profile.

### 6.7.3
- Security: Fixed a stored cross-site scripting (XSS) vulnerability. A volunteer could enter a name containing HTML character references (such as `&lt;` and `&gt;`) that passed sign-up validation. On the admin View Sign-ups page, the column filter dropdowns decoded that text and inserted it as HTML, so script could run in an administrator's browser. The filter dropdown options are now built as plain text, and sign-up text fields (first name, last name, item details) now reject HTML character references. A plain ampersand (e.g. "Smith & Jones") is still allowed. Thanks to Patchstack and the researcher who responsibly reported this issue.
- Fix: When upgrading from a 5.x version, the first admin page load after the update could hide some Sign-up Sheets menu items and existing sheets until the page was refreshed, because new capabilities added by the upgrade were not applied to the current user until the next page load. They now apply immediately.
- Tested with PHP 8.5.10 and WordPress 7.1.5

### 6.7.2
- Security: Guest validation cookie is now signed. The "pta_sus_validated_user" cookie used to remember a validated guest volunteer (when Enable Validation is on) was not signed, so someone who knew a guest volunteer's first name, last name and email could forge it to view and clear that volunteer's signups. The cookie is now HMAC-signed with the site's secret salt and includes a signed expiration time, and is verified wherever it is read. Guest volunteers who are currently validated will need to validate again once after updating. Thanks to the researcher who responsibly reported this issue.
- Tested with PHP 8.5.10 and WordPress 7.1.4

### 6.7.1
- Fix: PHP 8+ fatal error ("Attempt to assign property 'plugin' on bool") in the extension updater class that could occur on the Plugins page when WordPress's plugin dependency check requested plugin information and the update server request failed or returned no usable data. The updater now returns the original value so WordPress can fall back to its normal handling.
- Fix: Admin task time fields now keep focus after the time picker closes, so pressing Tab moves to the next field instead of jumping to the task modal's close button.
- New filter: pta_sus_email_template_can_delete - allows extensions to protect their own default email templates from deletion while the extension is active.
- New filter: pta_sus_email_template_type_label - allows extensions to change the "Type" column label for their email templates (e.g. "Waitlist Default" instead of "Custom") on the Email Templates admin page.
- Tested with PHP 8.5.10 and WordPress 7.1.4

### 6.7.0
- New: Added a "Trigger CRON Functions Now" button to the Tools page (CRON Functions section). Fires the actual pta_sus_cron_job WP-Cron event directly, running this plugin's own hourly tasks (reminders, rescheduled/cancelled event emails, expired cleanup) as well as anything hooked in by extensions (such as the Automated Emails add-on's scheduled trigger events) — useful for testing without installing a separate CRON manager plugin or waiting for the next scheduled run.
- Tested with PHP 8.5.10 and WordPress 7.1

### 6.6.0
- New: Cancel feature — added a "Cancel" option on the Sign Up Sheets All sheets list table to cancel an entire Sheet, one or more Tasks, or one or more Dates (Recurring sheets only). Clears the affected signups, optionally sends a Cancel notification email (new Cancel Email Template, selectable per sheet/task and available in Bulk Assignments), and never triggers the Waitlists extension's auto-fill-from-waitlist behavior.
- New hooks: pta_sus_before_cancel_sheet, pta_sus_sheet_cancelled, pta_sus_before_cancel_task, pta_sus_task_cancelled, pta_sus_before_cancel_dates, pta_sus_dates_cancelled, and pta_sus_before_delete_sheet_cascade (fires before a full sheet deletion's cascade begins, unlike pta_sus_before_delete_sheet which only fires after). Updates needed for the Waitlists, Custom Fields, Locations, and Automated Emails extensions to make full use of these for their own cleanup.
- Tested with PHP 8.5.7 and WordPress 7.0.2

### 6.5.0
- New: Added "Copy Selected Sheets" to the bulk actions on the admin All Sheets list, allowing you to duplicate multiple sheets at once.
- New: Added "Disable HTML Encoding for Validation Links" option to Email Settings. When HTML emails are enabled, validation links are automatically wrapped in a clickable anchor tag by default. Check this option to receive the raw URL instead — useful if your email templates already surround the {validation_link} tag with your own anchor tags.
- Fix: Date and Task/Item column headers were missing from the user signups table. Fixed.
- Tested with PHP 8.5.3 and WordPress 6.9.4

### 6.4.7
- Fix: Drag and drop of tasks to reorder them wasn't saving the new order correctly. Fixed.
- Tested with PHP 8.5.3 and WordPress 6.9.4

### 6.4.6
- Fix: Live search of users table updated to do separate searches of names and email fields since the WP_User_Query treats these as an "AND" condition instead of "OR". Email query split to a separate query and results merged with the name query to bypass that limitation of the WP_User_Query.
- Tested with PHP 8.5.3 and WordPress 6.9.4

### 6.4.5
- Fix: datatables2 library now defaults to including table footers in exports. Updated javascript to disable footers in exports to prevent getting an extra row of headers in the exported file.
- Fix: Updated js to get the correct title for datatables2 exports when using the newer server side rendering mode.
- Tested with PHP 8.5.3 and WordPress 6.9.4

### 6.4.4
- Fix: Modal task editor time display and validation fixes. Implemented automatic reformatting of entered times to the expected database format before validation.
- Tested with PHP 8.5.3 and WordPress 6.9.4
- 
### 6.4.3
- Compatibility update to allow for signup ID to be used as a parameter in the get_detailed_signups function. get_detailed_signup method added to the Signup class object.
- Tested with PHP 8.5.3 and WordPress 6.9.4

### 6.4.2
- Fix: Volunteers who are allowed to sign up for the same task more than once were incorrectly blocked with a "You are already signed up for another task in this time frame!" error when attempting their second signup. The time-overlap check was failing to recognize that the existing signup was for the very same task, causing it to treat it as a conflicting booking.
- Fix: When both the sheet-level "no duplicate times" setting and the global "Prevent Overlapping Signups" option were active, the time-conflict error message could appear twice. The duplicate message is now suppressed.
- Improvement: Internal object caching (used to avoid loading the same sheet, task, or signup from the database more than once per page load) has been refactored to use a dedicated cache registry. This resolves a conflict where the previous implementation could interfere with reading task or sheet settings during signup validation.
- Tested with PHP 8.5.3 and WordPress 6.9.4

### 6.4.1
- Added code to strip out any table type tags (tr, td, th, etc.) from inside task row cell content to prevent potential issues with datatables2.
- Tested with PHP 8.5.3 and WordPress 6.9.4

### 6.4.0
- New Bulk Assignments page added to admin menu to allow you to quickly assign email templates to multiple sheets or tasks at once.
- Bulk Assignments API for extensions to add their own items to the Bulk Assignment functions, such as Signup Templates from Custom Fields, Layout Templates from Customizer, Waitlists, Locations, and Groups (updates needed for each of those extensions)
- Fix: Task modal editor no longer attempts to read or validate the task's display-order `position` property from POST data. Position is managed exclusively by drag-and-drop reordering and should not be included in modal form saves. This also prevents a "Numbers only" validation error when an extension has a custom field whose slug is `position`.
- Fix: Task modal load (`ajax_get_task`) no longer pre-populates `task_position` in the base response array, allowing extension custom fields with a slug of `position` to correctly supply their value via the extension fields filter.
- Tested with PHP 8.5.3 and WordPress 6.9.4

### 6.3.3
- Minor update for new site initialization hooks on multi-site installs
- Tested with PHP 8.5.3 and WordPress 6.9.1

### 6.3.2
- Missing CSS file added to repo
- Tested with PHP 8.5.3 and WordPress 6.9.1

### 6.3.1 
- Updated the datatables2 library to include the responsive extension for responsive displays of tables on the front-end that use datatables (mostly via the Customizer's custom layouts and new All Tasks View)
- Added a filter hook to the pta_clean_redirect global function to allow extension to modify parameters
- Minor code changes and optimizations for extensions
- Added admin notices/messages system
- Tested with PHP 8.5.3 and WordPress 6.9.1

### 6.3.0
- Added sortable Author column to sheets list table as well as Author select to the sheet filters
- Added Author column to the View/Export All Data admin view, but only shows for admin and Sign Up Sheet managers. Authors will still only see their own sheets and no Author column
- Added new tasks template tag {task_signup_url} that will generate a direct link to the signup form for that task, as long as an associated date was also passed in by the function generating the email (a task date is needed for a signup)
- Added a "loading" overlay to the View/Export All Data page when using the new server side ajax rendering to make it more obvious the data is being fetched initially when the table has a large number of rows and it takes some time to generate
- Minor bug fixes and code optimization
- German translation file updated (PR from GitHub)
- Tested with PHP 8.5.3 and WordPress 6.9.1

### Version 6.2.0
- Added a reply-to email address field to the email templates system
- You can now use the {chair_name} and {chair_email} tags in the From name/email field and reply-to email field to automatically use the first valid chair name/email for a sheet with the email template
- Updated the older version 1.x datatables library to the newest version 2.x, and updated admin view scripts to use the newer methods. Both versions are still registered for backward compatibility with extensions that make use of the registered datatables library (e.g. Customizer)
- **Server-Side Admin DataTables:** Added optional server-side processing for the View Sheet Data and View All Data admin pages. Three modes: off (client-side, default), on (always server-side), and auto (server-side when row count exceeds a configurable threshold). Uses transient caching with automatic invalidation on any CRUD operation.
- **Integrated Report Builder:** Added a filter panel to the View All Data admin page with sheet multi-select, date range picker, and toggles for expired dates and empty slots. Works in both client-side and server-side DataTables modes.
- **Server-Side Export:** Admin DataTables export (Excel, CSV, PDF, Print) now has a dedicated server-side endpoint that applies the same active filters as the data view.
- **Developer API:** Added `PTA_SUS_Task_Functions::get_all_task_dates($args)` — a new static method returning all task-date combinations across all sheets as a flat array with availability counts. Used by the upcoming All Tasks Date View in the Customizer extension.

### Version 6.1.1
- Fixed global functions file not being loaded during plugin activation, causing fallback sanitization to be used when creating/migrating email templates
- Sign Up Sheets block now shows a groups multi-select field when the Groups extension is active, replacing the old plain text input 
- Tested with PHP 8.5.3 and WordPress 6.9.1

### Version 6.1.0
- **Centralized License Manager** - A new "Licenses" submenu page under Sign-up Sheets that lets you manage license keys for the main plugin and all extensions in one place. Includes an "Activate All" feature for All Access or bundle license keys.
- Added new option to disable signups after a task's start time has passed (Settings > Main Settings). When enabled, volunteers cannot sign up for tasks once the task date and start time have passed. Tasks without a start time are not affected.
- Added new sub-option to completely hide tasks from the public sign-up sheet once the task start time has passed (Settings > Main Settings). Only applies when the "Disable Signup After Task Start Time" option is also enabled. Tasks without a start time are not affected.
- Fixed task copy feature in the modal task editor carrying over dates and signup restrictions from the original task, which caused incorrect "date cannot be changed" warnings and stale dates appearing when copying tasks to a new sheet

### Version 6.0.3
- Fixed options initialization to properly handle fresh installs where options don't yet exist in the database
- Added automatic creation of system default email templates during options initialization, ensuring templates exist for fresh installs, upgrades, and file-upload installs that bypass the activation hook
- Fixed email sending to use the new template system as the primary source for subject, body, from name, and from email, with legacy email options as fallback only
- Fixed from name and from email fields from email templates not being applied when sending emails
- Fixed clear links not showing in the user signups list
- Fixed task modal editor not properly selecting extension dropdown values of 0 (e.g., "Use Sheet Template" for Custom Fields signup template selector), causing a blank selection to appear instead

### Version 6.0.2
-Added checks to the pta_sanitize_value global function to see if an array is already serialized for the database before sanitizing and serializing possibly a second time, which could cause issues in extensions that use this global function.
-Tested with PHP 8.5.0 and WordPress 6.9.1

### Version 6.0.1
- Fixed sheet first/last dates not updating when editing dates for Single sheet types
- Fixed admin signup edit validation incorrectly blocking edits when all task spots are filled
- Tested with PHP 8.5.0 and WordPress 6.9.1

### Version 6.0.0
**Major Release - New Features:**
- **Author System** - New "Signup Sheet Author" role for delegated management
- **Email Template Management** - Create and assign custom templates at sheet/task level
- **Modern Task Editor** - Modal-based interface with improved UX
- **Task Copying** - Reuse tasks across sheets
- **Author Filtering** - `author_id` and `author_email` shortcode parameters
- **Auto-fill Contact Info** - Pre-populate chair fields from current user

**Improvements:**
- Performance optimization with refactored core architecture
- Enhanced permission checks throughout admin
- Better bulk operations respecting author permissions
- Email template consolidation (migrates from Customizer extension)

### Version 5.8.2
- Fixed SQL error in `get_signup_ids()` function

### Version 5.8.x
- Date format fixes for international languages
- Action processing improvements on admin pages

### Version 5.0.0
**Major Release:**
- Validation system for non-WordPress user signups
- New Gutenberg blocks (Sign Up Sheets, User Signups List, Upcoming Events, Validation Form)
- CRON log file viewing
- PHP 7.4+ requirement

### Version 4.6.0
- HTML format emails
- Mobile responsive CSS option
- Automatic expired sheet cleanup
- Per-sheet email recipient settings
- Signup timestamp tracking

[View full changelog in readme.txt](readme.txt)

## License

This plugin is licensed under the [GNU General Public License v2.0](https://www.gnu.org/licenses/gpl-2.0.html).

## Author

**Stephen Sherrard** - [Stephen Sherrard Plugins](https://stephensherrardplugins.com)

---

*If this plugin helps your organization, please consider [making a donation](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=R4HF689YQ9DEE) to support continued development.*
