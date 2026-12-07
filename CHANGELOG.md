CHANGELOG
=========
v1.1.5 (December 07, 2026)
------
* Honors analysis_timeout_minutes while waiting for analysis to complete.
* Fixes false zero-issue results after SAST scan timeouts. Before, it could report zero issues as if the scan had come back clean.
* Renews expired AppScan sessions while waiting for scans to complete. Before, long-running scans could fail partway through the wait.
* SAST and SCA rescans now apply scan_name to the existing scan. If you omit scan_name, the action uses the GitHub repository name.

v1.1.4 (November 04, 2026)
------
* Includes security fixes.

v1.1.3 (September 16, 2026)
------
* Includes security updates and resolves proxy issues.

v1.1.2 (August 31, 2026)
------
* Added support for viewing build and pull request (PR) scan summaries on the job summary page.

v1.1.1 (August 6, 2026)
------
* Fixed an issue that caused execution failures on Windows runners.

v1.1.0 (July 2, 2026)
------
* Added support for incremental scan and rescan.

v1.0.1 (November 2, 2022)
------
* Fixed a bug where spaces were not allowed in the scan_name field

v1 (October 31, 2022)
------
* Initial Release
