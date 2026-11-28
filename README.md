# Free-text sig mapping

This project maps free-text outpatient medication sig instructions into standardized structured fields using a notebook workflow.

## Project contents

- `sig mapping tool.ipynb` — primary notebook for batch parsing and mapping.
- `.env.example` — template for required Azure OpenAI environment variables.

## Structured output fields

The notebook outputs mapped rows with these fields:

- `Sig`
- `Dose`
- `Dose_Unit`
- `Route`
- `Frequency`
- `Admin_Instructions`
- `PRN1`
- `PRN2`
- `Duration_in_days`
- `Cannot_Map`

## Setup

1. Create and activate a Python environment.
2. Install dependencies used by the notebook:

   ```bash
   pip install pandas openpyxl openai
   ```

3. Copy the environment template and set your own values:

   ```bash
   cp .env.example .env.local
   ```

4. Export variables in your shell (or load from your local env workflow):

   ```bash
   export AZURE_OPENAI_ENDPOINT="https://<your-resource>.openai.azure.com/"
   export AZURE_OPENAI_DEPLOYMENT="<deployment-name>"
   export AZURE_OPENAI_API_KEY="<your-api-key>"
   export AZURE_OPENAI_API_VERSION=""
   ```

## Running

1. Open `sig mapping tool.ipynb`.
2. Place your input CSV (for example, `test_sigs_to_map.csv`) in the repository folder.
3. Run notebook cells top-to-bottom to generate mapped output CSV files.
