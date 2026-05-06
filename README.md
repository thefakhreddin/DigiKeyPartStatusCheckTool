# DigiKey BOM Part Status Checker

Reads an Excel BOM and checks whether each DigiKey part number (in columns **P/N Mfg. 1**, **P/N Mfg. 2**, **P/N Mfg. 3**) is active, obsolete, or unavailable.

---

## Prerequisites

- Python 3.9+
- A DigiKey developer account → [developer.digikey.com](https://developer.digikey.com)

---

## Setup

### 1 — Create and activate a virtual environment

```bash
python -m venv .venv

# macOS / Linux
source .venv/bin/activate

# Windows (PowerShell)
.venv\Scripts\Activate.ps1
```

### 2 — Install dependencies

```bash
pip install -r requirements.txt
```

### 3 — Get DigiKey API credentials

1. Log in at [developer.digikey.com](https://developer.digikey.com) and go to **My Apps**.
2. Create a new app — select the **Production** environment and enable the **Product Information** API.
3. Copy your **Client ID** and **Client Secret**.

### 4 — Configure the notebook

Open `bom_digikey_checker.ipynb` and fill in **Cell 1**:

```python
DIGIKEY_CLIENT_ID     = "YOUR_CLIENT_ID_HERE"
DIGIKEY_CLIENT_SECRET = "YOUR_CLIENT_SECRET_HERE"
BOM_FILE              = "bom.xlsx"          # path to your BOM
```

---

## Usage

```bash
jupyter notebook bom_digikey_checker.ipynb
```

1. Set credentials and `BOM_FILE` in **Cell 1**.
2. Run all cells (**Kernel → Restart & Run All**).
3. **Cell 7** displays results — rows with warnings are highlighted in red.
4. **Cell 8** optionally exports flagged parts to `bom_warnings.xlsx`.

### Expected BOM format

| Ref Des | P/N Mfg. 1 | P/N Mfg. 2 | P/N Mfg. 3 | … |
|---------|------------|------------|------------|---|
| C1      | 399-C1005… |            |            |   |

The columns `P/N Mfg. 1 / 2 / 3` must contain **DigiKey part numbers**.  
Empty cells are skipped automatically.

### Warning statuses

Parts with any of these statuses will be flagged:

| Status | Meaning |
|--------|---------|
| Obsolete | No longer manufactured |
| Discontinued | DigiKey will not restock |
| Last Time Buy | Final purchase window open |
| Not For New Designs | Not recommended for new designs |
| Not Found | Part number not found in DigiKey catalog |
