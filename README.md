# TxnProbe

A small transaction API and a tool that attacks it to find money bugs:
double debit on retries, double spend, daily limit bypass and ledger mismatch.

<p align="center">
  <img src="payment_flow.gif" alt="Payment flow in TxnProbe" width="800">
</p>


## Run
    pip install -r requirements.txt
    python -m uvicorn app.main:app
    python -m probe.run          # second terminal

API docs: http://127.0.0.1:8000/docs
<p align="center">
  <img src="txn_01.jpg" alt="Money transfer" width="600">
</p>
## See it catch bugs
Stop the server, set `UNSAFE=1`, start it and run the probe again.
PowerShell: `$env:UNSAFE="1"` (remove with `Remove-Item Env:UNSAFE`).

## Test
    python -m pytest -q

## Docker
    docker build -t txnprobe .
    docker run -p 8000:8000 txnprobe

Amounts are integers in paise. This is a learning project without authentication.
