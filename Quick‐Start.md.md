# Quick Start

Run these commands in your terminal (`zsh`/`bash`).

## 1) Clone and Set Up Python Environment

```bash
git clone https://github.com/markjayson13/IPEDS_Paneling.git
cd IPEDS_Paneling
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install --upgrade pip
python3 -m pip install pandas pyarrow duckdb openpyxl xlrd pyyaml requests beautifulsoup4 matplotlib
