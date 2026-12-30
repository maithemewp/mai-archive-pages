# Changelog

## 1.4.6 (12/30/26)
* Fixed: On PHP older than 8.1 the plugin now turns itself off with a notice in the Dashboard, instead of taking the whole site down.

## 1.4.5 (12/6/26)
* Changed: Updated the plugin updater to version 6.0.

## 1.4.4 (11/10/26)
* Fixed: The archive content buttons no longer show on terms of private taxonomies, which have no archive page.
* Changed: Requires PHP 8.1, the same as Mai Engine.

## 1.4.3 (5/26/26)
* Changed: Updated the updater for PHP 8.4 support.

## 1.4.2 (12/5/24)
* Changed: Updated the updater.
* Changed: Change processed content processing order to match Mai Engine and WP.

## 1.4.1 (1/3/24)
* Fixed: Only load choices in the archive page editor. Fixes error when it trying to load fields on other screens.

## 1.4.0 (12/28/23)
* Added: Support for author archives and search results pages.
* Added: New setting to choose whether the content be inside the entries container or full width outside of the container.
* Changed: Revert default before content to inside the content-sidebar-wrap.

## 1.3.1 (11/27/23)
* Changed: Moves before content before content-sidebar-wrap element.
* Changed: Updated the updater.

## 1.3.0 (8/2/23)
* Added: [Developers] Moved class methods to helper functions for more flexibility.

## 1.2.3 (6/05/23)
* Added: Support for PHP 8.1.
* Fixed: Revert and fix `get_post_type()` again.

## 1.2.2 (5/30/23)
* Fixed: `get_post_type()` was returning false in some scenarios so archive content would not display.

## 1.2.1 (1/20/22)
* Fixed: Plugin url, file security, and function name coding standards.

## 1.2.0 (5/21/21)
* Added: Support for PHP 8.

## 1.1.1 (4/14/21)
* Changed: Use "Add Archive Content" verbiage if content does not exist, and "Edit Archive Content" if content does exist.

## 1.1.0 (4/7/21)
* Added: Now you can add/edit content after the archive entries too!
* Changed: Edit content links are now dropdowns of the default Edit links in the toolbar.

## 1.0.1 (2/13/21)
* Added: Mai logo icon to updater.

## 1.0.0
* Initial release
