# PAN Number Validation — SQL Project (PostgreSQL)

A compact, production-ready SQL solution to **clean, validate, and categorize Indian PAN numbers** and generate a **summary report**. Built entirely with PostgreSQL (PL/pgSQL), this project follows a clear, case-study style structure that you can reuse in your portfolio.

---

## 📁 Project Structure

```
├── pan.sql                        # All SQL objects: tables, 
├── PAN Number Validation - Problem Statement.pdf
├── README.md                      # You are here
├── PAN Number Validation Dataset.csv
└── PAN Number Validation Dataset.xlsx
```

---

## 🔎 Problem Overview

We are given a column of PAN numbers that may contain missing values, duplicates, inconsistent casing, and invalid formats. The goal is to:

1. **Clean** the raw inputs.
2. **Validate** each PAN against official format and business rules.
3. **Categorize** each record as **Valid PAN** or **Invalid PAN**.
4. **Report** totals: processed, valid, invalid, and missing/incomplete.

---

## ✅ Validation Rules (Business Logic)

A PAN must:

* Be **exactly 10 characters**.
* Match pattern: **`AAAAA9999A`**

  * First 5: uppercase **letters** `A–Z`
  * Next 4: **digits** `0–9`
  * Last 1: uppercase **letter** `A–Z`
* **No adjacent repeats** within the first 5 letters (e.g., `AABCD` ❌, `AXBCD` ✅)
* **No full 5-letter sequence** in the first 5 (e.g., `ABCDE`, `BCDEF` ❌)
* **No adjacent repeats** within the 4 digits (e.g., `1123` ❌, `1923` ✅)
* **No full 4-digit sequence** (e.g., `1234`, `2345` ❌)

> Example valid PAN: `AHGVE1276F`

---

## 🛠️ Tech Stack

* **Database:** PostgreSQL 12+
* **Language:** SQL, PL/pgSQL

---

---

## 🧩 Design Notes & Rationale

* **Pure SQL/PLpgSQL**: No external dependencies; easy to deploy.
* **Deterministic helpers**: Small utilities do one thing well and are reusable.
* **Idempotent staging**: Safe to rerun after truncating/loading new files.
* **View as contract**: Downstream tools (BI/ELT) can read `vw_valid_invalid_pans` without coupling to internal logic.

---


## 📌 Notes & Assumptions

* The **sequence check** uses strict +1 increments (A→B, 1→2). Mixed-case or mixed-type strings do not count as sequences.
* Regex enforces the **structural PAN pattern**; business rules add **quality gates**.
* If your dataset includes **non-ASCII** characters or special symbols, add pre-filters before cleaning.

---


## 🧰 Troubleshooting

* Ensure your role has rights for `CREATE FUNCTION/VIEW/TABLE`.
* If `\COPY` fails, check file permissions and server `COPY` vs client `\COPY` semantics.
* For Excel inputs, export to **CSV** with a single header `pan_number`.

---

## 📬 Contact

* **Author:** Chanchal Mahor
* **Email:** chanchal01232@gmail.com
* **LinkedIn:** https://www.linkedin.com/in/chanchalmahor/


