# NodeSetPrism OPC UA Viewer — Offline OPC UA NodeSet2 (`UANodeSet`) Model Inspector, Validator, Diff & Codegen for JetBrains IDEs

[![JetBrains Marketplace](https://img.shields.io/badge/JetBrains_Marketplace-%2337172-000000?logo=jetbrains)](https://plugins.jetbrains.com/plugin/37172-nodesetprism-opc-ua-viewer)
[![Portal](https://img.shields.io/badge/Docs_%26_Reference-ediprism.github.io%2Fnodeset%2F-6D28D9)](https://ediprism.github.io/nodeset/)
[![Execution](https://img.shields.io/badge/Execution-100%25_Offline_%26_Air--Gapped-10B981)](https://ediprism.github.io/privacy.html)
[![Platform](https://img.shields.io/badge/JetBrains_IDEs-2025.1%2B_(CLion_%2F_RustRover_%2F_IDEA_%2F_Rider_%2F_PyCharm)-087CFA)](https://plugins.jetbrains.com/plugin/37172-nodesetprism-opc-ua-viewer)

**Deterministic, 100% offline / air-gapped industrial automation information-model workbench for `OPC UA NodeSet2` (`UANodeSet` XML, `.uanodeset`, `.nodeset2`) featuring zero-hijack AddressSpace exploration across all 8 OPC UA NodeClasses, `NamespaceUri`/`Alias`/Namespace-0 DataType & `AccessLevel` resolution, offline structural validation, semantic `Ctrl+D` NodeSet diff, 1-click `C99 (open62541)` / `Rust` / `Java (Eclipse Milo)` / `Python (asyncua)` `NodeId` codegen, and deterministic `HmacSHA256` Factory NDA scrubbing across all JetBrains IDEs.**

![NodeSetPrism Live IDE Walkthrough](./assets/nodesetprism-showcase.gif)

---

## Live JetBrains IDE Captures

| Feature | Live Capture |
| :--- | :--- |
| **Zero-Hijack OPC UA NodeSet2 AddressSpace & References** | ![AddressSpace & References](./assets/01-opcua-addressspace-and-references.png) |
| **`UADataType` Struct / Enum Fields & Namespace Inspector** | ![DataType Struct Fields](./assets/02-opcua-datatype-struct-and-fields.png) |
| **Offline `NodeSet2` Validator (`NodeId`, `ns=X`, References)** | ![NodeSet2 Validator](./assets/03-nodeset2-validator-id-ns-refs.png) |
| **Semantic OPC UA Information Model Diff (`Ctrl+D`)** | ![Semantic Model Diff](./assets/04-semantic-opcua-model-diff-ctrl-d.png) |
| **1-Click `C99 (open62541)`, `Rust`, `Java (Milo)` & `Python` Codegen** | ![Multi-Language NodeId Codegen](./assets/05-c99-rust-java-python-nodeid-codegen.png) |
| **Deterministic `HmacSHA256` Factory NDA Scrubber (`Alt+Shift+R`)** | ![Factory NDA Scrubber](./assets/06-factory-nda-nodeset-scrubber.png) |

---

## Free Tier vs. `[Pro]` Feature Matrix

| Capability | Free Tier | `[Pro]` Tier (14-Day Free Trial) |
| :--- | :---: | :---: |
| **Zero-Hijack `<UANodeSet>` `.xml` & `.uanodeset`/`.nodeset2` AddressSpace Explorer (All 8 NodeClasses)** | Yes | Yes |
| **Automatic `NamespaceUri`, `<Aliases>`, Namespace 0 DataType, `ValueRank`, `AccessLevel` & `<References>` Inspector** | Yes | Yes |
| **Struct / Enum `<Definition>` Field Viewer & Click-to-Line Navigation + Zero Startup Nag Modals** | Yes | Yes |
| **Offline `NodeSet2` Validator (Duplicate `NodeId`, Out-of-Range `ns=X`, Dangling References, Unresolved DataTypes, Duplicate Sibling `BrowseName`)** | — | **Yes** |
| **Semantic `UANodeSet` Revision Diff (`Alt+Shift+B` & Native `Ctrl+D`) Masking `LastModified` Timestamps & XML Churn** | — | **Yes** |
| **1-Click `C99 (open62541)`, `Rust`, `Java (Milo)`, `Python (asyncua)` `NodeId` Codegen, CSV Export & Factory NDA Scrubber (`Alt+Shift+R`)** | — | **Yes** |

---

## Legal, Privacy & Support

- **Privacy & Air-Gapped Security Attestation:** [PRIVACY.md](./PRIVACY.md) • [ediprism.github.io/privacy.html](https://ediprism.github.io/privacy.html)
- **End-User License Agreement (EULA):** [EULA.md](./EULA.md) • [ediprism.github.io/eula.html](https://ediprism.github.io/eula.html)
- **Release Notes:** [CHANGELOG.md](./CHANGELOG.md)
- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/EdiPrism/nodesetprism/issues)

*OPC UA and UANodeSet are specifications and trademarks of the OPC Foundation (IEC 62541). NodeSetPrism is an independent clean-room developer tool by EdiPrism and is not affiliated with, endorsed by, or sponsored by the OPC Foundation or JetBrains s.r.o.*
