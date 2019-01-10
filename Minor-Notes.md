## Remove Warning messages from LiveView on startup in MacOS
On Mac You can remove spurious warning messages (`MessageTracer: load_domain_whitelist_search_tree:73: Search tree file's format version number (0) is not supported` and `MessageTracer: Falling back to default whitelist`) from LiveView on startup by running this command in the command line:

```
xattr -w format_version 1 "/Library/Application Support/CrashReporter/SubmitDiagInfo.domains"
```

This command only needs to be run once.  