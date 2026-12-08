---
title: LTS 2023.58 / LTS 2023-HF58
description: Discover what's new in LTS 2023.58 / LTS 2023-HF58
review:
   comment: ''
   date: '2026-12-08'
   status: ok
labels:
    - release-notes
toc: true
tree_item_index: 0
hidden: true
---

{{! multiexcerpt name='nuxeo-server-updates-2023-58'}}
# What's New in LTS 2023.58 / LTS 2023-HF58

## Do Not Warn for Unknown Dependency on Conflict Package in Offline Mode

No more Unknown dependency warnings for conflicting packages when installing packages offline.

When running `nuxeoctl mp-install` in offline mode, packages referenced as conflicts by installed packages but not available locally (e.g. `nuxeo-audit-opensearch1` and `nuxeo-search-client-opensearch1`, conflicting with the installed `opensearch2` packages) are no longer reported as `Unknown dependency` warnings, but logged at debug level. Unknown dependencies, and unknown conflicts in online mode, are still logged as warnings.
## Add Thundering Herd Protection to DirectoryCache Entry Loading

Added thundering herd protection to directory cache entry loading.

On a directory cache miss, for example right after a cache invalidation or entry expiration, concurrent requests for the same entry now load it only once from the directory backend: `DirectoryCache#getEntry` relies on the single-flight `Cache#computeIfAbsent` API, and the other requests wait for the result. This prevents excessive memory consumption and backend load when expensive entries, such as groups with a very large number of members, are reloaded under concurrency.
## Security Fixes

This release also contains security fixes.

{{! /multiexcerpt}}
