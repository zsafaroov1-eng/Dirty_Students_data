# 🧹 Student Data Cleaning Pipeline

A data wrangling project that transforms a heavily corrupted student dataset from **Maab Educational Center** into a clean, analysis-ready CSV using Python.

---

## 📌 Project Overview

The raw dataset (`super_dirty_students.csv`) contained numerous data quality issues across multiple columns — including incorrect data types, inconsistent formatting, null values, logical errors, and unparsed nested structures. This project systematically addresses each issue column by column and exports a cleaned output file.

---

## 📁 Project Structure

```
├── main.ipynb                        # Main Jupyter Notebook with all cleaning steps
├── super_dirty_students.csv          # Raw input dataset (dirty data)
└── super_dirty_students_cleaned.csv  # Cleaned output dataset
```

---

## 🔍 Data Quality Issues Found

| # | Issue | Description |
|---|-------|-------------|
| 1 | Incorrect data types | Numbers stored as strings, dates stored as Unix timestamps or plain text |
| 2 | Inconsistent formatting | Mixed date formats, currency symbols, course name variants |
| 3 | Missing values | Null entries across age, score, phone, email, address, and profile columns |
| 4 | Logical errors | GPA values exceeding 5.0, attendance percentages above 100% |
| 5 | Special characters | Extra symbols in phone numbers, emails, and monetary values |
| 6 | Unparsed structured data | Addresses stored as raw strings, profile data stored as JSON strings |
| 7 | Duplicate / invalid records | Rows with no name, no email, and no phone number |

---

## 🛠️ Cleaning Steps

### `name`
- Stripped leading and trailing whitespace
- Dropped rows where name, email, and phone were all missing simultaneously

### `age`
- Converted word-form ages (e.g., `"twenty"`) to integers
- Removed trailing text (e.g., `"years"`)
- Imputed null values with the **median** age
- Cast to `int` dtype

### `gender`
- Stripped whitespace and applied title case
- Standardized partial entries (e.g., `"F"`, `"Fem"`) to `"Female"`
- Filled nulls with `"Not prefer"`

### `score`
- Converted word-form scores (e.g., `"ninety"`) to numeric
- Replaced null values with `"Unknown"`

### `phone`
- Extracted valid 10-digit phone numbers using RegEx
- Reformatted to standard `+1-XXX-XXX-XXXX` format
- Filled unmatched entries with `"Unknown"`

### `city`
- Stripped extra whitespace

### `email`
- Lowercased and stripped whitespace
- Collapsed duplicate dots and `@` symbols (e.g., `"..@@@"` → `".@"`)
- Removed leading non-alphanumeric characters
- Replaced null and non-standard values with `"Unknown"`

### `date_of_join` & `event_time`
- Converted Unix epoch timestamps to proper datetime objects
- Parsed all string-based date formats using `pd.to_datetime()`

### `course`
- Removed non-alphabetic characters
- Standardized variants: `"Data..."`, `"Ds"` → `"Data Science"` | `"Py..."` → `"Python"`

### `attendance`
- Stripped symbols and whitespace
- Capped values exceeding 100% to `100`
- Filled nulls with `"Unknown"`

### `gpa`
- Converted word-form values (e.g., `"four point five"`) to floats
- Removed dashes and replaced commas with dots
- Scaled values greater than 5.0 by dividing by 10 (e.g., `45.0` → `4.5`)

### `remarks`
- Stripped whitespace and applied sentence capitalization
- Filled nulls with `"No remark"`

### `money_spent`
- Replaced commas with dots for decimal consistency
- Removed all non-numeric characters
- Cast to `float` dtype

### `address_raw`
- Replaced broken/corrupted address strings with `"Unknown"`
- Parsed into three separate columns using string splitting and RegEx:
  - `addr_postal` — 6-digit postal code
  - `addr_city` — city name
  - `addr_district` — district name (validated against `"District"` keyword)

### `profile_json`
- Parsed JSON-formatted strings using `ast.literal_eval()`
- Handled invalid JSON entries (`"INVALID_JSON_DATA"`) gracefully
- Expanded into four separate columns: `hobbies`, `skills`, `family`, `devices`
- Filled nulls with appropriate placeholder strings

---

## ⚙️ Technologies Used

| Tool | Purpose |
|------|---------|
| Python 3 | Core programming language |
| Pandas | Data manipulation and cleaning |
| RegEx (`re`) | Pattern matching and string extraction |
| `ast` | Safe parsing of JSON-like strings |
| Jupyter Notebook | Interactive development environment |

---

## 🚀 How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/student-data-cleaning.git
   cd student-data-cleaning
   ```

2. Install dependencies:
   ```bash
   pip install pandas jupyter
   ```

3. Launch the notebook:
   ```bash
   jupyter notebook main.ipynb
   ```

4. Run all cells. The cleaned dataset will be saved as `super_dirty_students_cleaned.csv`.

---

## 📊 Output

The final cleaned dataset contains **22 structured columns**, including the newly parsed address fields and profile attributes, ready for downstream analysis or visualization.

---

## 👤 Author

**Zaxriddin Safarov**  
Data Analyst | Python · Pandas · SQL
