Geolexica Desktop demo notes

There would be more of a dance required to ensure smooth functionality.


Things you can try:

* Search queries & viewing concepts can be tried in different languages
* Editing & committing terms with the Done button (WIP: problematic now, fails with error), viewing uncommitted changes works like in the updated ITU OB Editor version.
    * When concept window shows red asterisk in top right, it means changes are being saved to filesystem (plus some an extra timeout). Green checkmark means no uncommitted changes.
* Entry status can be selected


Troubleshooting:

* App data resides in ~/Library/Application Support/isotc211-geolexica-desktop. Maybe keep that directory open just in case
* To remove cloned repo, remove ~/Library/Application Support/isotc211-geolexica-desktop/geolexica-database.
* To reset app settings, remove remove ~/Library/Application Support/isotc211-geolexica-desktop/isotc211-geolexica-settings.yaml


Quirks & unsupported:

* During initial launch, without cloned repository, the application WILL NOT retry if you supply wrong password :(
    * To resolve this issue, remove cloned repo
    * Same about username (which is fastest troubleshot by removing the settings YAML file)
* Application data handling is not optimised, and it may shortly be slow to respond at certain times when it re-reads concepts from filesystem. To keep it less obvious, it is recommended to avoid rash actions, e.g. after committing changes (including pressing the green “Done” button).
* Pressing Enter on keyboard does not work in password prompt, need to click commit :(
* Reviews are read-only :(
* Some terms in the database happen to have localized values in entry_status field. App will show any existing value, but menu will only allow selecting English words valid, retired, superseded as entry status value.
* Notes and examples are not shown yet, only comments
* YAML dump creates diffs, since dumping behavior is different than tc211-termbase. Even if no changes were made, there may be a diff & uncommitted changes present if YAML was dumped for whatever reason.


Features added since Glossarist:

* New commit workflow, change status is on top right of the concept list/search window
* More languages are available in the menu & search
* Support for entry status, classification, review (limited, with date stamps)
* Entry status / classification are shown in concept list
* Support for authoritative source ref and clause (as plain strings), in addition to previously supported link URL value
