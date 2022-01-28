You can navigate this page by searching the directory name in your browser.

Or, you can write `https://github.com/bibledit/cloud/wiki/Index-of-Directories/#[DIRECTORY_NAME]` in your browser's URL bar.

This page contains relevant basic explanations for each directory and its contents of the source tree.

Because Bibledit is basically a web application with a built-in browser engine, so around a third of the directories here contains:
* a markup, `index.html`
* a server side display logic, `index.cpp`
* a client side display logic, `index.js` (a sixth of the directories)
* a server side internal logic, `logic.cpp`

The rest are internal logic.

***
### _access_
This directory only contains internal logic. The internal logic contained here is for managing access level of users.

As Bibledit is a multi-user application and are aimed for translation teams, so access level management are required as there are different roles in Bible translation teams.

### _assets_
This directory contains parts of pages and the logic to display pages. The parts of pages contained here are the page's header, footer, and a couple functionalities. The logic to display pages contained here are both for parts of pages (`assets/header.cpp`) and whole pages (`assets/view.cpp`). The logic includes error handling.

The logic to display whole pages is basically an implementation of the [template engine](https://github.com/bibledit/cloud/wiki/Index-of-Directories#flate) (`flate/flate.cpp`).


### _bb_

### _bibles_
This directory is empty by default. It would contain USFM split into Bibledit's unique file system database directory structure.

Bibledit's unique file system database directory structure is:
* a USFM file split by chapter named `100000001`,
* inside a directory that's recognized as a chapter named by the chapter's number,
* inside a directory that's recognized as a Bible book named by the Bible book's index number,
* inside a directory that's recognized as the whole Bible named by the Bible's chosen name.

### _book_

### _bootstrap_

### _changes_

### _checks_

### _checksum_

### _classes_

### _client_

### _collaboration_

### _compare_

### _config_

### _confirm_

### _consistency_

### _consultations_

### _css_

### _database_

### _databases_

### _demo_

### _developer_

### _dialog_

### _dtl_

### _dyncss_

### _edit_

### _editone2_

### _editor_

### _editusfm_

### _email_

### _esword_

### _executable_

### _export_

### _exports_

### _filter_

### _flate_
This directory only contains internal logic. The internal logic contained here is for generating HTML templates.

The Flate template engine recognizes three types of markup unique to Bibledit: zones, variables, and string localization calls (to `locale/translate.cpp`.

**Zones**
Syntax example in an `index.html` file:
```html
<!-- #BEGINZONE display_topbar -->

<div id="topbar" class="menu-advanced">

<!-- .. more code .. -->

</div>

<!-- #ENDZONE display_topbar -->
```

Corresponding configuration in an `index.cpp`:
```cpp

```

### _fonts_

### _git_

### _help_

### _html_

### _i18n_

### _images_

### _index_

### _ipc_

### _jobs_

### _journal_

### _jquery_

### _jsonxx_

### _ldap_

### _lexicon_

### _library_

### _livetest_

### _locale_

### _logbook_

### _man_

### _manage_

### _mapping_

### _mbedtls_

### _mbedtls.old_

### _menu_

### _microtar_

### _mimetic098_

### _miniz_

### _navigation_

### _nicedit_

### _nmt_

### _notes_

### _notifit_

### _obfuscate_

### _odf_

### _olb_

### _paratext_

### _parsewebdata_

### _personalize_

### _pix_

### _pkgdata_

### _processes_

### _public_

### _pugixml_

### _quill_

### _rangy13_

### _read_

### _redirect_

### _related_

### _resource_

### _revisions_

### _rss_

### _search_

### _sendreceive_

### _session_

### _setup_

### _slip_

### _sources_

### _sprint_

### _sqlite_

### _statistics_

### _stb_

### _styles_

### _sword_

### _sync_

### _system_

### _tags_

### _tasks_

### _tbsx_

### _text_

### _timer_

### _tmp_

### _trash_

### _unittests_

### _user_

### _utf8_

### _utf8proc_

### _versification_

### _webbb_

### _webserver_

### _workspace_
