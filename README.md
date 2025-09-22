# Task 1: Data Cleaning and Preprocessing

## Dataset
- **File:** `netflix_data.xlsx` (contains two sheets)
  - **Sheet 1:** `netflix_titles` → Original dataset
  - **Sheet 2:** `cleaned_netflix` → Cleaned dataset
- **Rows/Columns:** Original = 8,707 × 12 → Cleaned = 8,707 × 12

## Handling Missing Values
- Missing values were treated as follows:

| Column        | Missing Values | Percentage (%) |
|---------------|----------------|----------------|
| show_id       | 0              | 0.00           |
| type          | 0              | 0.00           |
| title         | 0              | 0.00           |
| director      | 2,634          | 29.91          |
| cast          | 825            | 9.37           |
| country       | 831            | 9.44           |
| date_added    | 10             | 0.11           |
| release_year  | 0              | 0.00           |
| rating        | 4              | 0.05           |
| duration      | 3              | 0.03           |
| listed_in     | 0              | 0.00           |
| description   | 0              | 0.00           |

- **Filling strategy:**
  - `director`, `cast`, `country`, `rating`, `duration` → filled with `"Unknown"`.
  - `date_added` → missing values replaced with placeholder `"01-01-2000"`.

## Standardization
- `type` column normalized to **Movie / TV Show**.  
- `date_added` converted to consistent format `dd-mm-yyyy`.  
- `duration` column removed in the cleaned dataset for simplicity.  

## Duplicates
- Checked for duplicates → **0 duplicate rows found**.

## Outcome
- Dataset is **clean, consistent, and ready for analysis**.  
- Missing values are handled, data types are consistent, and text/column formatting standardized.  
- Both original and cleaned datasets are provided in one Excel file for comparison.
