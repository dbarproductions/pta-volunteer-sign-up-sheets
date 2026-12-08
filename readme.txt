=== Volunteer Sign Up Sheets ===
Contributors: DBAR Productions
Donate link: https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=R4HF689YQ9DEE
Tags: Volunteer, Volunteers, Sign Up, Signup, Events
Requires at least: 6.0
Requires PHP: 7.4
Tested up to: 7.1.4
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html
Stable tag: 6.7.4

Easily create and manage sign-up sheets for activities and events, while protecting the privacy of the volunteers' personal information.

== Description ==

An alternative to sites like SignUpGenius for your events, this plugin lets you keep your signup sheets on your own site. Easily create and manage sign up sheets for your school, organization, business, or anything else where people need to sign up.

**Documentation:** https://stephensherrardplugins.com/docs/pta-volunteer-sign-up-sheets-documentation/

**Key Features:**

* Four event types: Single, Recurring, Multi-Day, and Ongoing
* Author System for delegated sheet management (v6.0)
* Email Template Management with sheet/task level assignment (v6.0)
* Modern modal-based task editor (v6.0)
* Validation system for non-WordPress user signups (v5.0)
* HTML or plain text email templates
* Two reminder emails per sheet
* Gutenberg blocks and shortcodes
* DataTables admin interface with export to Excel, CSV, PDF
* GDPR privacy integration
* Extensive hooks and filters for customization

**Available Extensions:**

* [Calendar Display](https://stephensherrardplugins.com/plugins/pta-volunteer-sign-up-sheets-calendar-display/)
* [Custom Fields](https://stephensherrardplugins.com/plugins/pta-volunteer-sign-up-sheets-custom-fields/)
* [Customizer](https://stephensherrardplugins.com/plugins/pta-volunteer-sign-up-sheets-customizer/)
* [Groups](https://stephensherrardplugins.com/plugins/pta-volunteer-sign-up-sheet-groups/)
* [Waitlists](https://stephensherrardplugins.com/plugins/volunteer-sign-up-sheets-waitlists/)
* [Mailchimp](https://stephensherrardplugins.com/plugins/volunteer-sign-up-sheets-mailchimp/)
* [Automated Emails](https://stephensherrardplugins.com/plugins/volunteer-sign-up-sheets-automated-and-conditional-emails/)

== Installation ==

1. Download the plugin from https://stephensherrardplugins.com/plugins/pta-volunteer-sign-up-sheets/
2. Upload via WordPress Admin > Plugins > Add New > Upload Plugin
3. Activate the plugin
4. Enter your license key for automatic updates

== Frequently Asked Questions ==

= Is there documentation? =

Yes! Full documentation is available at:
https://stephensherrardplugins.com/docs/pta-volunteer-sign-up-sheets-documentation/

= How do I display the signup sheets? =

Use the "Sign Up Sheets" block in the block editor, or use the shortcode [pta_sign_up_sheet] on any page.

= Where do I submit feature requests? =

Please submit feature requests here (not in the support forum):
https://stephensherrardplugins.com/support/forum/feature-requests/pta-volunteer-sign-up-sheet-feature-requests/

== Changelog ==
= 6.7.4 =
* Security: Fixed a broken access control issue in the public signup form. The form's hidden user ID could be changed by the person submitting it, so a visitor who was not logged in could attach a signup to another user's account and fill in that user's empty first name, last name and phone fields. A submitted user ID is now only accepted from users who can sign up other people (live search), and signup form data is only saved to a user's profile for the logged-in user's own account or an account the current user is allowed to edit. Thanks to Wordfence and the researcher who responsibly reported this issue.
* New filter: pta_sus_can_update_user_meta - controls whether signup form data may be saved to a user's profile.

= 6.7.3 =
* Security: Fixed a stored cross-site scripting (XSS) vulnerability. A volunteer could enter a name containing HTML character references (such as "&lt;" and "&gt;") that passed sign-up validation. On the admin View Sign-ups page, the column filter dropdowns decoded that text and inserted it as HTML, so script could run in an administrator's browser. The filter dropdown options are now built as plain text, and sign-up text fields (first name, last name, item details) now reject HTML character references. A plain ampersand (e.g. "Smith & Jones") is still allowed. Thanks to Patchstack and the researcher who responsibly reported this issue.
* Fix: When upgrading from a 5.x version, the first admin page load after the update could hide some Sign-up Sheets menu items and existing sheets until the page was refreshed, because new capabilities added by the upgrade were not applied to the current user until the next page load. They now apply immediately.
* Tested with PHP 8.5.10 and WordPress 7.1.5

= 6.7.2 =
* Security: Guest validation cookie is now signed. The "pta_sus_validated_user" cookie used to remember a validated guest volunteer (when Enable Validation is on) was not signed, so someone who knew a guest volunteer's first name, last name and email could forge it to view and clear that volunteer's signups. The cookie is now HMAC-signed with the site's secret salt and includes a signed expiration time, and is verified wherever it is read. Guest volunteers who are currently validated will need to validate again once after updating. Thanks to the researcher who responsibly reported this issue.
* Tested with PHP 8.5.10 and WordPress 7.1.4

= 6.7.1 =
* Fix: PHP 8+ fatal error ("Attempt to assign property 'plugin' on bool") in the extension updater class that could occur on the Plugins page when WordPress's plugin dependency check requested plugin information and the update server request failed or returned no usable data. The updater now returns the original value so WordPress can fall back to its normal handling.
* Fix: Admin task time fields now keep focus after the time picker closes, so pressing Tab moves to the next field instead of jumping to the task modal's close button.
* New filter: pta_sus_email_template_can_delete - allows extensions to protect their own default email templates from deletion while the extension is active.
* New filter: pta_sus_email_template_type_label - allows extensions to change the "Type" column label for their email templates (e.g. "Waitlist Default" instead of "Custom") on the Email Templates admin page.
* Tested with PHP 8.5.10 and WordPress 7.1.4

= 6.7.0 =
* New: Added a "Trigger CRON Functions Now" button to the Tools page (CRON Functions section). Fires the actual pta_sus_cron_job WP-Cron event directly, running this plugin's own hourly tasks (reminders, rescheduled/cancelled event emails, expired cleanup) as well as anything hooked in by extensions (such as the Automated Emails add-on's scheduled trigger events) — useful for testing without installing a separate CRON manager plugin or waiting for the next scheduled run.
* Tested with PHP 8.5.10 and WordPress 7.1

= 6.6.0 =
* New: Cancel feature — added a "Cancel" option on the Sign Up Sheets All sheets list table to cancel an entire Sheet, one or more Tasks, or one or more Dates (Recurring sheets only). Clears the affected signups, optionally sends a Cancel notification email (new Cancel Email Template, selectable per sheet/task and available in Bulk Assignments), and never triggers the Waitlists extension's auto-fill-from-waitlist behavior.
* New hooks: pta_sus_before_cancel_sheet, pta_sus_sheet_cancelled, pta_sus_before_cancel_task, pta_sus_task_cancelled, pta_sus_before_cancel_dates, pta_sus_dates_cancelled, and pta_sus_before_delete_sheet_cascade (fires before a full sheet deletion's cascade begins, unlike pta_sus_before_delete_sheet which only fires after). Updates needed for the Waitlists, Custom Fields, Locations, and Automated Emails extensions to make full use of these for their own cleanup.
* Tested with PHP 8.5.7 and WordPress 7.0.2

= 6.5.0 =
* New: Added "Copy Selected Sheets" to the bulk actions on the admin All Sheets list, allowing you to duplicate multiple sheets at once.
* New: Added "Disable HTML Encoding for Validation Links" option to Email Settings. When HTML emails are enabled, validation links are automatically wrapped in a clickable anchor tag by default. Check this option to receive the raw URL instead — useful if your email templates already surround the {validation_link} tag with your own anchor tags.
* Fix: Date and Task/Item column headers were missing from the user signups table. Fixed.
* Tested with PHP 8.5.3 and WordPress 6.9.4

= 6.4.7 =
* Fix: Drag and drop of tasks to reorder them wasn't saving the new order correctly. Fixed.
* Tested with PHP 8.5.3 and WordPress 6.9.4

= 6.4.6 =
* Fix: Live search of users table updated to do separate searches of names and email fields since the WP_User_Query treats these as an "AND" condition instead of "OR". Email query split to a separate query and results merged with the name query to bypass that limitation of the WP_User_Query.
* Tested with PHP 8.5.3 and WordPress 6.9.4

= 6.4.5 =
* Fix: datatables2 library now defaults to including table footers in exports. Updated javascript to disable footers in exports to prevent getting an extra row of headers in the exported file.
* Fix: Updated js to get the correct title for datatables2 exports when using the newer server side rendering mode.
* Tested with PHP 8.5.3 and WordPress 6.9.4

= 6.4.4 =
* Fix: Modal task editor time display and validation fixes. Implemented automatic reformatting of entered times to the expected database format before validation.
* Tested with PHP 8.5.3 and WordPress 6.9.4

= 6.4.3 =
* Compatibility update to allow for signup ID to be used as a parameter in the get_detailed_signups function. get_detailed_signup method added to the Signup class object.
* Tested with PHP 8.5.3 and WordPress 6.9.4

= 6.4.2 =
* Fix: Volunteers who are allowed to sign up for the same task more than once were incorrectly blocked with a "You are already signed up for another task in this time frame!" error when attempting their second signup. The time-overlap check was failing to recognize that the existing signup was for the very same task, causing it to treat it as a conflicting booking.
* Fix: When both the sheet-level "no duplicate times" setting and the global "Prevent Overlapping Signups" option were active, the time-conflict error message could appear twice. The duplicate message is now suppressed.
* Improvement: Internal object caching (used to avoid loading the same sheet, task, or signup from the database more than once per page load) has been refactored to use a dedicated cache registry. This resolves a conflict where the previous implementation could interfere with reading task or sheet settings during signup validation.
* Tested with PHP 8.5.3 and WordPress 6.9.4

= 6.4.1 =
* Added code to strip out any table type tags (tr, td, th, etc.) from inside task row cell content to prevent potential issues with datatables2.
* Tested with PHP 8.5.3 and WordPress 6.9.4

= 6.4.0 =
* New Bulk Assignments page added to admin menu to allow you to quickly assign email templates to multiple sheets or tasks at once.
* Bulk Assignments API for extensions to add their own items to the Bulk Assignment functions, such as Signup Templates from Custom Fields, Layout Templates from Customizer, Waitlists, Locations, and Groups (updates needed for each of those extensions)
* Fix: Task modal editor no longer attempts to read or validate the task's display-order `position` property from POST data. Position is managed exclusively by drag-and-drop reordering and should not be included in modal form saves. This also prevents a "Numbers only" validation error when an extension has a custom field whose slug is `position`.
* Fix: Task modal load (`ajax_get_task`) no longer pre-populates `task_position` in the base response array, allowing extension custom fields with a slug of `position` to correctly supply their value via the extension fields filter.
* Fix: Settings save logic now uses null-coalescing fallbacks when reading fields from the submitted form data, preventing PHP notices when a field is absent from `$_POST` (e.g., unchecked checkboxes or fields added/removed between plugin versions).
* Tested with PHP 8.5.3 and WordPress 6.9.4

= 6.3.3 =
* Minor update for new site initialization hooks on multi-site installs
* Tested with PHP 8.5.3 and WordPress 6.9.1

= 6.3.2 =
* Missing CSS file added to repo
* Tested with PHP 8.5.3 and WordPress 6.9.1

= 6.3.1 =
* Updated the datatables2 library to include the responsive extension for responsive displays of tables on the front-end that use datatables (mostly via the Customizer's custom layouts and new All Tasks View)
* Added a filter hook to the pta_clean_redirect global function to allow extension to modify parameters
* Minor code changes and optimizations for extensions
* Added admin notices/messages system
* Tested with PHP 8.5.3 and WordPress 6.9.1

= 6.3.0 =
* Added sortable Author column to sheets list table as well as Author select to the sheet filters
* Added Author column to the View/Export All Data admin view, but only shows for admin and Sign Up Sheet managers. Authors will still only see their own sheets and no Author column
* Added new tasks template tag {task_signup_url} that will generate a direct link to the signup form for that task, as long as an associated date was also passed in by the function generating the email (a task date is needed for a signup)
* Added a "loading" overlay to the View/Export All Data page when using the new server side ajax rendering to make it more obvious the data is being fetched initially when the table has a large number of rows and it takes some time to generate
* Minor bug fixes and code optimization
* German translation file updated (PR from GitHub)
* Tested with PHP 8.5.3 and WordPress 6.9.1

= 6.2.0 =
* Added a reply-to email address field to the email templates system
* You can now use the {chair_name} and {chair_email} tags in the From name/email field and reply-to email field to automatically use the first valid chair name/email for a sheet with the email template
* Updated the older version 1.x datatables library to the newest version 2.x, and updated admin view scripts to use the newer methods. Both versions are still registered for backward compatibility with extensions that make use of the registered datatables library (e.g. Customizer)
* Added optional server-side DataTables processing for the View Sheet Data and View All Data admin pages. Three modes are available: off (client-side only, default), on (always server-side), and auto (server-side when the total row count exceeds a configurable threshold). Server-side mode uses transient caching (5-minute TTL, auto-invalidated on any data change) for improved performance with large datasets.
* Added an integrated Report Builder filter panel to the View All Data admin page, allowing filtering by specific sheets (multi-select), date range, and toggles for showing expired dates and empty slots. Works in both client-side and server-side DataTables modes.
* Admin DataTables export (Excel, CSV, PDF, Print) now supports server-side mode via a dedicated export endpoint, applying the same active filters as the data view.
* Admin DataTables column filter dropdowns (in server-side mode) are now populated from the actual distinct values in the filtered dataset, refreshing automatically after each page/search change.
* Added new developer API: PTA_SUS_Task_Functions::get_all_task_dates($args) - a new static method that returns all task-date combinations across all sheets as a flat array, with availability counts pre-calculated. Used by the upcoming All Tasks Date View in the Customizer extension.

= 6.1.1 =
* Fixed global functions file not being loaded during plugin activation, causing fallback sanitization to be used when creating/migrating email templates
* Sign Up Sheets block now shows a groups multi-select field when the Groups extension is active, replacing the old plain text input
* Tested with PHP 8.5.3 and WordPress 6.9.1

= 6.1.0 =
* NEW: Centralized License Manager - A new "Licenses" submenu page under Sign-up Sheets that lets you manage license keys for the main plugin and all extensions in one place. Includes an "Activate All" feature for All Access or bundle license keys.
* Added new option to disable signups after a task's start time has passed (Settings > Main Settings). When enabled, volunteers cannot sign up for tasks once the task date and start time have passed. Tasks without a start time are not affected.
* Added new sub-option to completely hide tasks from the public sign-up sheet once the task start time has passed (Settings > Main Settings). Only applies when the "Disable Signup After Task Start Time" option is also enabled. Tasks without a start time are not affected.
* Fixed task copy feature in the modal task editor carrying over dates and signup restrictions from the original task, which caused incorrect "date cannot be changed" warnings and stale dates appearing when copying tasks to a new sheet

= 6.0.3 =
* Fixed options initialization to properly handle fresh installs where options don't yet exist in the database
* Added automatic creation of system default email templates during options initialization, ensuring templates exist for fresh installs, upgrades, and file-upload installs that bypass the activation hook
* Fixed email sending to use the new template system as the primary source for subject, body, from name, and from email, with legacy email options as fallback only
* Fixed from name and from email fields from email templates not being applied when sending emails
* Fixed clear links not showing in the user signups list
* Fixed task modal editor not properly selecting extension dropdown values of 0 (e.g., "Use Sheet Template" for Custom Fields signup template selector), causing a blank selection to appear instead

= 6.0.2 =
* Added checks to the pta_sanitize_value global function to see if an array is already serialized for the database before sanitizing and serializing possibly a second time, which could cause issues in extensions that use this global function.
* Tested with PHP 8.5.0 and WordPress 6.9.1

= 6.0.1 =
* Fixed sheet first/last dates not updating when editing dates for Single sheet types
* Fixed admin signup edit validation incorrectly blocking edits when all task spots are filled
* Tested with PHP 8.5.0 and WordPress 6.9.1

= 6.0.0 =
* NEW: Author System - "Signup Sheet Author" role for delegated sheet management
* NEW: Email Template Management - Create and assign custom templates at sheet/task level
* NEW: Modern Task Editor - Modal-based interface for easier task management
* NEW: Task Copying - Reuse tasks across sheets
* NEW: Author Filtering - author_id and author_email shortcode/block parameters
* NEW: Auto-fill Contact Info - Pre-populate chair fields from current user
* IMPROVED: Performance optimization with refactored core architecture
* IMPROVED: Enhanced permission checks throughout admin interface
* IMPROVED: Bulk operations respect author permissions
* IMPROVED: Email template consolidation (auto-migrates from Customizer extension)
* Database upgrade functions add new features without plugin deactivation

= 5.8.2 =
* Fixed SQL error in get_signup_ids() function

= 5.8.1 =
* Fix for date format on View/Export All Data page for non-English languages
* Fixed Text Registry action hook for Customizer compatibility

= 5.8.0 =
* Reworked action processing on admin sheets list to prevent duplicate actions on page reload

= 5.7.0 =
* Added login link to consolidated signup row message
* Refactored admin messages for consistency
* Allow HTML in messages with wp_kses_post sanitization
* Moved signup database functions to Signups Functions class

= 5.6.8 =
* Updated get_detailed_signups to allow retrieval of all signups without filters

= 5.6.7 =
* Compatibility fix for Member Directory Contact Emails template tag
* Added missing autocomplete listener script

= 5.6.6 =
* Added {task_date} template tag
* Fixed duplicate row IDs on add/edit tasks page

= 5.6.5 =
* Copied sheets now default to hidden

= 5.6.4 =
* Fixed security check when clearing signups from admin
* Allow zero in required item details field

= 5.6.1 =
* Replaced GitHub updater with software licensing system

= 5.5.5 =
* Sanitize/escape values in Upcoming Events widget
* Fixed translation text domain loading
* CSS fix for Divs display option

= 5.5.0 =
* New email template tags
* Improved template tag helper UI

= 5.4.0 =
* Template Tags Helper feature for email templates
* Fix for {contact_emails} template tag

= 5.3.0 =
* Email template tag functions in separate class
* Switched to vanilla JS autocomplete

= 5.2.0 =
* Clear time option: days or hours
* Clear calculation uses task start time if available

= 5.1.0 =
* Require Validation to Signup option
* Option to disable validation email CC

= 5.0.0 =
* NEW: Validation system for non-WordPress user signups
* NEW: Updated Gutenberg blocks with live preview
* NEW: User Signups List, Upcoming Events, and Validation Form blocks
* NEW: [pta_validation_form] shortcode
* NEW: CRON log file viewing
* Requires PHP 7.4+

= 4.6.0 =
* HTML format emails option
* Automatic expired sheet deletion
* Mobile responsive CSS option
* Per-sheet email recipient settings
* Signup timestamp tracking

= 4.5.0 =
* Database check for filled spots with appropriate error message

= 4.0.0 =
* Move signups between sheets/tasks/dates
* Disable confirmation/reminder emails option
* DataTables StateSave module
* Changed translation text domain

For older changelog entries, see the plugin's GitHub repository.
