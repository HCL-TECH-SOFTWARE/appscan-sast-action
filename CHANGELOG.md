CHANGELOG
=========
v1.1.5 (December 10, 2026)
------
* The action now honors analysis_timeout_minutes when waiting for analysis to complete.
* Fixed false zero-issue results after SAST scan timeouts.
* The action now renews expired AppScan sessions while waiting for scans to complete.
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
