# Data Dictionary 

Use this page to find original variable names and meanings.

## Files
- Full workbook (all source sheets): [`panel_var_reference.xlsx`](https://github.com/markjayson13/IPEDS_Paneling/blob/main/Customize_Panel/panel_var_reference_lookup.csv)
- Searchable flat file: `panel_var_reference_lookup.csv` [`panel_var_reference_lookup.csv`](https://github.com/markjayson13/IPEDS_Paneling/blob/main/Customize_Panel/panel_var_reference_lookup.csv)

## Fields
- `source_file`: IPEDS component/source
- `varName`: original variable name
- `varTitle`: short label
- `longDescription`: detailed definition
- `years`: years available

## How to use
1. Open `panel_var_reference_lookup.csv`.
2. Search `varName` (exact) or keyword in `varTitle` / `longDescription`.
3. Check `source_file` and `years` for context and coverage.

***

## How This Dictionary Was Built

Source script:
- `Variable references/panel_var_reference.py`

Run locally:
```bash
export IPEDS_ROOT="/path/to/IPEDS_Paneling"
python3 "$IPEDS_ROOT/Variable references/panel_var_reference.py"