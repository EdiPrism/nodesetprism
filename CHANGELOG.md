# Changelog — NodeSetPrism OPC UA Viewer

## [1.0.0] — 2026-12-07
- **Initial Release (`PNODESETPRISM`):**
  - Zero-hijack 4 KB `<UANodeSet>` detection across `.xml`, `.uanodeset`, and `.nodeset2` with AddressSpace Explorer across all 8 OPC UA NodeClasses, `NamespaceUri`/`Alias`/Namespace 0 DataType resolution, `ValueRank` & `AccessLevel` bitmask decoding, `<Definition>` field viewer, and forward/inverse `<References>` table.
  - `[Pro]` Offline `NodeSet2` validator catching duplicate `NodeId`s, out-of-range `ns=N` namespace indices, dangling `<Reference>`/`ParentNodeId` targets, unresolved `DataType` aliases, duplicate sibling `BrowseName`s, and write-only `AccessLevel`s.
  - `[Pro]` Semantic `UANodeSet` revision diff (`Alt+Shift+B` & `Ctrl+D`), 1-click `C99 (open62541)` / `Rust` / `Java` / `Python` `NodeId` constant codegen, CSV export, and deterministic `HmacSHA256` Factory NDA scrubber (`Alt+Shift+R`).
