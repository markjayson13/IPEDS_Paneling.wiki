Run these commands in your terminal (`zsh`/`bash`).

## 1) Clone and Set Up Python Environment

```bash
git clone https://github.com/markjayson13/IPEDS_Paneling.git
cd IPEDS_Paneling
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install --upgrade pip
python3 -m pip install pandas pyarrow duckdb openpyxl xlrd pyyaml requests beautifulsoup4 matplotlib
```

## 2) Build the Full Default Panel (2004-2024)
```
export IPEDS_ROOT="$PWD"

python3 Scripts/01_download_ipeds.py \
  --out-root "$IPEDS_ROOT/Raw_Cross_Section_Data" \
  --years "2004:2024"

python3 Scripts/02_dictionary_ingest.py \
  --root "$IPEDS_ROOT/Raw_Cross_Section_Data" \
  --output "$IPEDS_ROOT/Dictionary/dictionary_lake.parquet" \
  --output-csv "$IPEDS_ROOT/Dictionary/dictionary_lake.csv" \
  --codes-output "$IPEDS_ROOT/Dictionary/dictionary_codes.parquet" \
  --codes-output-csv "$IPEDS_ROOT/Dictionary/dictionary_codes.csv"

bash manual_commands.sh
```

## 3) Final Output Path
After completion, the final cleaned panel is: 2004_2024_IPEDS_clean_Panel_DS.parquet

## One-Line Alternative
```bash
git clone https://github.com/markjayson13/IPEDS_Paneling.git && cd IPEDS_Paneling && python3 -m venv .venv && source .venv/bin/activate && python3 -m pip install --upgrade pip && python3 -m pip install pandas pyarrow duckdb openpyxl xlrd pyyaml requests beautifulsoup4 matplotlib && export IPEDS_ROOT="$PWD" && python3 Scripts/01_download_ipeds.py --out-root "$IPEDS_ROOT/Raw_Cross_Section_Data" --years "2004:2024" && python3 Scripts/02_dictionary_ingest.py --root "$IPEDS_ROOT/Raw_Cross_Section_Data" --output "$IPEDS_ROOT/Dictionary/dictionary_lake.parquet" --output-csv "$IPEDS_ROOT/Dictionary/dictionary_lake.csv" --codes-output "$IPEDS_ROOT/Dictionary/dictionary_codes.parquet" --codes-output-csv "$IPEDS_ROOT/Dictionary/dictionary_codes.csv" && bash manual_commands.sh
```

## Notes:

Runtime can be long (large raw files). 

Large outputs are expected under Panels/ and Checks/.



