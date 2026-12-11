# Bloom Scout Match

**Bloom** · [Gate](https://github.com/astyboyy-ship-it/bloom-gate) · [Boundary](https://github.com/astyboyy-ship-it/bloom-boundary) · [Harness](https://github.com/astyboyy-ship-it/bloom-harness) · [Exchange](https://github.com/astyboyy-ship-it/bloom-exchange) · [Scout Match](https://github.com/astyboyy-ship-it/bloom-scout-match) · [Run the open chain](https://github.com/astyboyy-ship-it/bloom-scout/blob/main/TESTING.md#the-black-box-chain-without-npm-install) · [Request a pilot](https://github.com/astyboyy-ship-it/bloom-scout-match/issues/new?title=Pilot%20request&body=Company%20size%3A%0ARenewals%20in%20the%20next%2090%20days%3A%0A%0APlease%20do%20not%20attach%20any%20files%20here.)

Renewal defense for SaaS and vendor contracts, run on your own machine. It reads the renewal files you choose,
finds the savings and the price increases above your cap, and drafts the negotiation with each vendor.
Nothing counts as a saving until someone approves it by name. The engine, not the approver, signs the receipt:
its relay key signs a hash that binds the decision, the approver's name and the proposal. Checking the receipt
later proves the engine recorded an approval; it does not prove who gave it.

> **The engine is not public yet.** This repository explains how an audit works and how to pilot one on redacted
> files. The open, runnable parts of Bloom are linked above.

## How a renewal audit runs

1. **You choose 5 to 10 files:** contracts or order forms (PDF with a text layer), invoices or billing exports and
   seat or usage reports (CSV), renewal notices (TXT or JSON). Redact names and card numbers first if you prefer.
2. **It reads them on your machine.** The engine makes no network calls and calls no model. The vendor drafts are
   fixed templates filled with your own numbers and dates, never generated text.
3. **It writes a brief:**
   - the savings it can show from your own numbers;
   - the price increases above your cap;
   - the items it will not settle alone, marked `NEEDS_HUMAN_VERIFY`.
4. **You approve.** A saving counts only after someone approves it by name. The engine signs the approval
   receipt (the approver signs nothing), and the run's evidence file keeps it.

## What has been measured

Only public contract documents and fictional fixtures. No customer's numbers are published here, and none are
claimed.

## Pilot it on redacted vendor contracts

- **Open a [pilot request](https://github.com/astyboyy-ship-it/bloom-scout-match/issues/new?title=Pilot%20request).**
  Give your company size and how many renewals come up in the next 90 days.
- **Never attach contracts or invoices to an issue: issues are public.** We reply with a private way to share
  redacted files, then run the audit with you.

## Not built yet

- **The engine's code is not public.**
- **No connectors.** It reads files you export; it does not log in to your billing system or your SaaS admin
  consoles.
- **It drafts and never sends.** Every message to a vendor is yours to send.
