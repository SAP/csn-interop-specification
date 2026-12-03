---
sidebar_position: 4
title: SAP Datasphere
description: "CSN Interop CDS types mapped to SAP Datasphere CDS types during BDC Data Product import."
---

> <span className="feature-status-draft">DRAFT</span> This mapping definition is work in progress and may be subject to further change.

- Datasphere Data Types coming from here: [Link](https://help.sap.com/docs/SAP_DATASPHERE/c8a54ee704e94e15926551293243fd1d/2f39104e5bd847919b8daee1580c4f68.html)

<!-- prettier-ignore -->
|CDS | Datasphere | Comment |
|--- |----------- |-------- |
|`cds.Boolean`| `cds.Boolean`| |
|`cds.String` (length ) | `cds.String` | Datasphere Logic: IF `cds.String(length = undefined)` THEN `cds.String(length = 5000)` |
|`cds.LargeString` (length ) | `cds.LargeString` | Length is removed during import. |
|`cds.Integer`| `cds.Integer` | |
|`cds.Integer64`| `cds.Integer64` | |
|`cds.Decimal` (precision = p, scale = s) | `cds.Decimal` | |
|`cds.Decimal` (precision = p, scale = floating) | `cds.Decimal` | |
|`cds.Decimal` (no arguments) | `cds.DecimalFloat` | |
|`cds.Double` | `cds.Double` | |
|`cds.Date` | `cds.Date` | |
|`cds.Time` | `cds.Time` | |
|`cds.DateTime`| `cds.Timestamp` | sec precision |
|`cds.Timestamp`| `cds.Timestamp` | µs precision |
|`cds.UUID` | `cds.UUID` | |

|Datasphere | CDS | Comment |
|----------- |--- |-------- |
|`cds.hana.ST_GEOMETRY` |- |  Not supported by CSN Interop |
|`cds.hana.ST_POINT` |- |   Not supported by CSN Interop |
| to be completed |||
