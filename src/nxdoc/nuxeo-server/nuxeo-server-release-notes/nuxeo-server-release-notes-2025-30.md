---
title: LTS 2025.30 / LTS 2025-HF30
description: Discover what's new in LTS 2025.30 / LTS 2025-HF30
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

{{! multiexcerpt name='nuxeo-server-updates-2025-30'}}
# What's New in LTS 2025.30 / LTS 2025-HF30

## User and Group Search Find Nothing When the Keyword Has Several Words

User and group search match each word of a multi-word keyword.

User search, group search, and the group member filter (`/user/search`, `/group/search`, `/group/{id}/@users?q=`, and the Web UI Users & Groups page) now also find entries where each word of the keyword matches one of the search fields, in any order. For example, John Doe and Doe John both find John Doe.

- Results found today are still found: the whole keyword still matches as before, for instance, Van Damme or Human Resources.
- Matching follows the directory's substringMatchType. With the default subinitial, each word must match the start of a field.
- Repeated words are ignored. Beyond 5 distinct words, only the whole keyword is matched, which limits the load on the directory backend.
- Works with SQL, MongoDB, LDAP, and multiple directories.
## Do Not Warn for Unknown Dependency on Conflict Package in Offline Mode

No more Unknown dependency warnings for conflicting packages when installing packages offline.

When running `nuxeoctl mp-install` in offline mode, packages referenced as conflicts by installed packages but not available locally (e.g. `nuxeo-audit-opensearch1` and `nuxeo-search-client-opensearch1`, conflicting with the installed `opensearch2` packages) are no longer reported as `Unknown dependency` warnings, but logged at debug level. Unknown dependencies, and unknown conflicts in online mode, are still logged as warnings.
## Overriding a @WebObject by Type Name Is No Longer Deterministic in LTS 2025 (Web Types Collected in a HashSet): ClassCastException and Ignored Overrides

Restored deterministic WebEngine web type registration order.

WebEngine registers the web types of a module (`@WebObject`, `@WebAdapter`) following the bundle entries order again and keeps the first class declaring a given type, so the class serving the requests no longer changes between server starts.

A fragment bundle overrides a web type of its host when the host bundle declares the `Nuxeo-AllowOverride: true` manifest header, otherwise the host class wins and the ignored fragment class is logged at `WARN` level.
## Fix S3 Direct Upload for Big Files With Unknown MIME Type

Files uploaded with S3 direct upload no longer fail at the end of the upload when they have no MIME type.

## Multi-Directory Query Drops or Fails on Predicates Spanning Subdirectories

Multi-directory queries spanning several subdirectories return complete results.

Queries on a multi-directory that combine fields from different subdirectories no longer miss entries or fail:

- An OR returns the matches of one side when the other side matches nothing. Before, it returned nothing.
- A query with three or more conditions no longer fails with `No column: … for directory: …` when its first conditions target the same subdirectory.
- A condition on the `id` is no longer evaluated on an optional subdirectory, so entries without a row there are found.
## Add Thundering Herd Protection to DirectoryCache Entry Loading

Added thundering herd protection to directory cache entry loading.

On a directory cache miss, for example right after a cache invalidation or entry expiration, concurrent requests for the same entry now load it only once from the directory backend: `DirectoryCache#getEntry` relies on the single-flight `Cache#computeIfAbsent` API, and the other requests wait for the result. This prevents excessive memory consumption and backend load when expensive entries, such as groups with a very large number of members, are reloaded under concurrency.
## Use Single-Flight Cache#computeIfAbsent in Nuxeo Drive and LiveConnect Cache Loading

Added thundering herd protection to Nuxeo Drive and LiveConnect cache loading.

On a cache miss, for example right after a cache invalidation or entry expiration, concurrent requests for the same Nuxeo Drive synchronization roots, collection synchronization root members, LiveConnect files or Google Drive API responses now load them only once: `NuxeoDriveManagerImpl` and `AbstractLiveConnectBlobProvider` rely on the single-flight `Cache#computeIfAbsent` API, and the other requests wait for the result. This reduces repository queries and external API calls under concurrency. LiveConnect blob providers can use the new `AbstractLiveConnectBlobProvider#computeIfAbsentInCache(String, IOSupplier)` helper for their own cached calls.
## Security Fixes

This release also contains security fixes.

{{! /multiexcerpt}}
