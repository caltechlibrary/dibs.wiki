DIBS version 0.5 brings significant changes and new features, but it is also not fully backward compatible with version 0.4.  Apart from updating the `settings.ini` file (which has some format changes) and examining differences in the HTML page templates (if you made any changes in your local installation of DIBS), the most serious change is in the database object models used in the DIBS database.

We provide two scripts that we hope will help with migration. They are located in the [`admin`](https://github.com/caltechlibrary/dibs/tree/main/admin) subdirectory of the DIBS source tree.

* `export-data` can be used to produce CSV or JSON files out of the separate database tables in DIBS. It also has the option `--zip` to produce a single-file archive of everything.  This is particularly useful for migration: run export-data with `--format json --zip` and then use that in combination with `import-data`.
* `import-data` can be used to import an archive produced by `export-data`, to (re)load a DIBS database.
