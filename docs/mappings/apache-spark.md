---
sidebar_position: 1
title: Apache Spark
description: "CSN Interop types to Apache Spark types."
---

> <span className="feature-status-draft">DRAFT</span> This mapping definition is work in progress and may be subject to further change.

- Spark Data Types coming from here: [Link](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/data_types.html)

|CDS | Spark / Delta Lake |  Comment | 
|--- |------------------- |-------- |
|`cds.Boolean`| BOOLEAN | |
|`cds.String` (length ) | STRING | |
|`cds.LargeString` (length ) | STRING | |
|`cds.Integer`| INT | |
|`cds.Integer64`| BIGINT | |
|`cds.Decimal` (precision = p, scale = s)| DECIMAL(p,s) | |
|`cds.Decimal` (precision = p, scale = floating) | ***not supported*** | Decimal with scale = floating is not supported in spark |
|`cds.Decimal` (no arguments) | ***not supported*** | |
|Amounts with Currencies `cds.Decimal` (precision = 34, scale = 4) | `cds.Decimal(34, 4)` | Since spark does not support `cds.DecimalFloat` we use cds.Decimal(34,4) as compromise |
|`cds.Double`| DOUBLE | |
|`cds.Date`| DATE | |
|`cds.Time`| STRING | |
|`cds.DateTime` | TIMESTAMP | sec precision |
|`cds.Timestamp`| TIMESTAMP | µs precision |
|`cds.UUID` | STRING | |
