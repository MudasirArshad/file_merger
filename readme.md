# ZAPTA TECH – Advanced CSV / Excel Merger & Dedup Tool 📊

ZAPTA TECH File Merger is a professional desktop application designed to merge thousands of CSV and Excel files into a unified dataset.

It allows intelligent column mapping, optional deduplication, automatic normalization, and safe export handling — built for real-world business data workflows.

This repository contains official executable releases only.

---

## 🎯 Designed For

- Data Analysts  
- CRM & Lead Management Teams  
- Marketing Teams  
- Operations Teams  
- Businesses handling large structured datasets  

---

## 🚀 Core Capabilities

- Merge thousands of CSV / Excel files
- Smart column name normalization
- Flexible master column mapping
- Multi-column source consolidation
- Optional deduplication
- Safe corrupted row handling
- Large dataset sheet auto-splitting
- Detailed status & processing logs
- Professional structured workflow

---

## 📥 Download & Run

1. Go to the **Releases** section.
2. Download the latest `.exe` file.
3. Double-click to launch.
4. No installation required.

> If Windows shows a security prompt, click **More Info → Run Anyway**.

---

# 🧠 How It Works (Step-by-Step)

---

## STEP 1 – Load Data Files

- Click **Load CSV / Excel Files**
- Select one or multiple files
- Supported formats:
  - CSV (.csv)
  - Excel (.xlsx, .xls)
- Corrupted files or invalid rows are skipped automatically
- Check **Status / Logs** for loading details

---

## STEP 2 – Source Columns & Preview

- All detected columns appear in the **Source Columns** list
- Select or deselect columns as needed
- Multiple selection supported
- Column preview updates automatically and shows:
  - Sample values
  - Files where the column exists
- Use the **Search box** to quickly filter columns

**Note:**  
All column names are automatically normalized to lowercase for consistency.

---

## STEP 3 – Create Master Column Mapping

- Enter a name in **Master Column Name**
- Select one or more related source columns
- Click **Add Mapping**
- Selected columns are hidden to prevent duplication

### Important Rules

- Each master column name must be unique
- Duplicate master names are not allowed
- To modify a mapping, remove it first

---

## STEP 4 – Manage Mappings

- All mappings appear in the **Mapping List**
- Select a mapping and click **Remove Mapping** to:
  - Delete the mapping
  - Restore source columns back to the list

---

## STEP 5 – Optional Deduplication

- Select one master column
- Click **Set Dedup Column**
- Duplicate rows will be removed based on that column

**Important:**
- Deduplication is optional
- If no column is selected, you will be prompted before continuing

---

## STEP 6 – Merge & Export

- Click **Merge Files**
- All files are merged into one dataset
- Deduplication is applied only if selected
- Choose where to save the output file

### Export Details

- Output format: Excel (.xlsx)
- Large datasets are automatically split into multiple sheets
- A clean default filename is suggested automatically

---

# 🔄 Reset & Recovery

Click **Clear / Reset** to start a new session.

This clears:
- Loaded files
- Column mappings
- Dedup settings
- Logs and previews

---

# ⚠️ Notes & Best Practices

- Errors never stop the application
- Corrupted rows are safely skipped
- Always review **Status / Logs** after merging
- Large file sets may take time — wait until processing completes

---

# 🖥 System Requirements

- Windows 10 / 11
- 64-bit system recommended
- Supports CSV and Excel file formats

---

# 📦 Repository Structure

This repository contains:
- Executable releases
- Version history (Tags)
- Documentation

Source code is not included.

---

# 👤 Author

Muhammad Mudasir  
[Contact](https://linktr.ee/Muhammad_Mudasir)

---
