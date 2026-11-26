# construction-doc-reader

An AI reader for the paperwork subcontractors and suppliers send a general contractor: quotes, invoices, bids and change orders. Each trade formats these its own way. The reader turns every one into the same record: the document number and dates, the scope lines (each with quantity, unit, unit price and amount as numbers, plus the pay application columns for schedule of values lines), the total, subtotal, tax, retainage, payments to date, contract sums, the markup percent, the schedule impact in days, the document it cites (an RFI or ASI), what's included and excluded, the payment terms, and what a project manager should push back on before signing. It is told today's date, so it flags expired quotes and passed deadlines. A clean document gets no flags; checks that found no problem go in a separate notes list.

It runs on five real documents from my DC renovation jobs in 2025 and 2026, with client and vendor names and addresses removed:

| Document | Total | One thing it caught |
|---|---:|---|
| HVAC invoice | $12,500 | A 2-ton air handler paired with a 1.5-ton heat pump |
| HVAC change orders | $4,300 | $1,600 of rework caused by the drywall sequence, and roof damage risk pushed onto the GC |
| HVAC estimate | $27,500 | No mention of the mechanical permit, and seven exclusions that land on four other trades |
| Lead abatement invoice | $8,725 | The document says it isn't a contract, but asks for a nonrefundable payment |
| Slab and waterproofing bid | $21,728 | A claim that no permit is needed on a DC basement, which should be confirmed with the building department first |

The page also rolls all five into a job cost view by project and cost code.

## Files

- `index.html` is the whole reader: the five worked examples, the roll-up, and a box to paste your own document. The paste box calls Claude when the page runs as a Claude artifact. On any other host it stays hidden and the worked examples still work.
- `prompt.md` is the extraction prompt. It has a `detail` setting. `private` is the default: it removes people's names, phone numbers and addresses, and gives company names as roles only. `full` keeps everything as written, for test documents and your own paperwork, and adds the vendor address and phone, contacts, project address and contract date.
- `schema.json` is the record every document becomes.

## How it checks a document

1. Read the document as written. Nothing gets rounded, renamed or guessed.
2. Check it the way a GC would, and flag only a concrete problem with money, scope, time or terms: mismatched equipment, permits nobody owns, risk shifted to the GC, deposits, expiry dates, and math that doesn't add up.
3. Return one record, ready for a job cost or procurement tool to take in.

---

Built by [Miles Gray](https://github.com/xmilesx), a licensed general contractor in Washington, DC.
