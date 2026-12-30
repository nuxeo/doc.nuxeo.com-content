---
title: NEV 2.3.0
description: Release notes for Nuxeo Enhanced Viewer 2.3.0
tree_item_index: 893
review:
  comment: ''
  date: '2023-02-13'
  status: ok
toc: true
---

{{! multiexcerpt name='nuxeo-enhanced-viewer-updates'}}
## What's new in NEV 2.3.0

{{#> callout type='warning' heading='Breaking Change'}}
If you deploy NEV in a self-managed way, the following breaking change applies:

Hazelcast was upgraded from 3.12.x to 4.x, which means that NEV prior to 2.3.x can not interact with NEV after 2.3.x.

If you have deployed NEV in High Availability mode with Hazelcast, you can not do the rolling upgrade when updating to this version. The previous UI stack has to be shutdown before deploying the new version.
{{/callout}}

### {{> anchor 'summary'}} Summary

<div class="table-scroll">
<table class="hover">
<tbody>
<tr>
<th colspan="1">NEV Version</th>
<td colspan="1">2.3.0</td>
</tr>
<tr>
<th colspan="1">Upgraded components</th>
<td colspan="1">ARender Rendition, ARender Previewer (Nuxeo ARender connector)</td>
</tr>
<tr>
<th colspan="1">ARender Rendition version</th>
<td colspan="1">nuxeo-arender-document-service-broker 2.3.0, nuxeo-arender-document-renderer 2.3.0, nuxeo-arender-document-converter 2.3.0, nuxeo-arender-document-text-handler 2.3.0</td>
</tr>
<tr>
<th colspan="1">ARender Previewer (Nuxeo ARender connector) version</th>
<td colspan="1">nuxeo-arender-ui 2.3.0</td>
</tr>
</tbody>
</table>
</div>

### Improved Compatibility With Microsoft Office Files

This release introduces a new rendering engine that provides better compatibility when viewing complex Microsoft Office Word, Excel and Powerpoint files.
<br/>[[NEV-68](https://hyland-sync.atlassian.net/browse/NEV-68)]

## Noteworthy Changes

- When using content redaction, downloading any file format with redactions returns a redacted PDF file instead of showing an error.<br/>[[NEV-78](https://hyland-sync.atlassian.net/browse/NEV-78)]

## Learn More

[More information about released changes and fixed bugs](https://hyland-sync.atlassian.net/issues?jql=project%20%3D%20NEV%20AND%20%22text%20fix%20version%5Bshort%20text%5D%22%20~%20%22%27arender-2.3.0%27%22%20ORDER%20BY%20created%20DESC) is available in our bug tracking tool.

{{! /multiexcerpt}}
