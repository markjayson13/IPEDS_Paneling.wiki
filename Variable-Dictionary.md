## Variable Dictionary (for Custom Panel Selection)

Before selecting variables, check the dictionary to confirm exact `varName`, meaning, and year coverage.

### Dictionary files
- Full workbook: `Variable references/panel_var_reference.xlsx`
- Build script: `Variable references/panel_var_reference.py`

### Rebuild dictionary workbook (optional)
```bash
export IPEDS_ROOT="/path/to/IPEDS_Paneling"
python3 "$IPEDS_ROOT/Variable references/panel_var_reference.py"
