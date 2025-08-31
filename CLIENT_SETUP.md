# Client Setup

## 1) Environment
- Copy `.env.sample` to `.env` and fill values.
- Never commit `.env`.

## 2) Email Sending (Instantly/Gmail)
- Connect Gmail (OAuth) inside Instantly.
- Set sending limits, warmup off, daily cap (e.g., 50–100).

## 3) Verification (Bouncer/ZeroBounce)
- Add API key.
- Set min deliverability threshold (e.g., 0.7).

## 4) Run
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python pipeline_runner.py --in data/input.csv --out data/output.csv
