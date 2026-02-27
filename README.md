# OCX Dashboard

Streamlit dashboard for viewing customer freight orders and shipment trends from an Excel source.

## Status

- Legacy prototype (kept public as a reference implementation)
- Not intended for production deployment without security and data handling hardening

## What it does

- Provides a simple login screen for demo customer accounts
- Loads order data from a local Excel export
- Filters orders by customer and shipment status
- Displays shipment trends (status, delivery destinations, postal code distribution)

## Tech Stack

- Python
- Streamlit
- Pandas
- Altair

## Run Locally

```bash
git clone https://github.com/tonianev/ocx-dashboard.git
cd ocx-dashboard
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
streamlit run streamlit_app.py
```

## Notes

- Current login credentials in code are demo-only placeholders.
- Dataset file in this repo is for local demo purposes.
- For production use: move auth to a secure provider, externalize secrets, and replace local files with governed data access.

## License

MIT. See [LICENSE](LICENSE).
