### 2.0.0 (current):
* Fixes [#2](https://github.com/iazami/IMDBi/issues/2): using cURL in case that url-fopen was not enabled.
* new: implement an option to activate/deactivate automatic poster download.

### 2.0.0-beta:
* new: refactor entire source code
* new: plugin is now available in both english and persian.
* new: improving meta box UI.
* new: uploading poster automatically via url.
* new: custom poster size.
* fixed: search results are now editable.
* fixed: ajax search crashing.
* fixed: crawler crash causes.
* fixed: leaking out data.
* fixed: shortcode issues.
* fixed: `imdbi()` is now expecting one argument.
* fixed: `imdbi('poster')` is now only return poster url.
* fixed: `imdbi_check()` is now expecting meta box name as argument ( eg: `imdbi_check('year')` ).

#### 1.5
* Store posters into wordpress upload directory.
* Add shortcode.
* redesign ui.
* Fix bugs.

#### 1.4
* Store Inforamtion In "wp_postmeta" Wp Table.
* Fix loading Custom Jquery lib.

#### 1.3
* Fix feedback page.

#### 1.2
* Fix Addressing Problem.


#### 1.1
* Fix Addresing Problem.
* Changing Image encoding To "Base64".
* Functions parameters Is Not Case Sensitive.

#### 1.0
* first relase.