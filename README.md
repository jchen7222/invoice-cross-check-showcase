# Invoice Cross-Check

Finds the differences between an invoice and its packing list, and sends anything doubtful to a person.

One AI model reads the documents, models from other providers check what it read, and plain
arithmetic checks both. A document passes only if what was read is what is printed and the
documents agree.

![Billed 12 boxes, listed 11: one box to verify](images/quantity-check.png)

> This page shows what the program does and what comes out of it. **The source code is private.
> Interviewers can ask for access** on the application, or by opening an
> [issue](https://github.com/jchen7222/invoice-cross-check-showcase/issues).
>
> All documents here are invented. All results come from **simulated models**: the program has not
> been measured with live AI models or with real client documents yet.

## How it works

```mermaid
flowchart LR
    A[Invoice and<br/>packing list] --> B[One model reads]
    B --> C[Rules without AI<br/>sums, quantities, evidence]
    B --> D[Other models check]
    C --> E{Problem<br/>found?}
    D --> E
    E -- no --> F[Pass]
    E -- yes --> G[One model corrects,<br/>rules run again]
    G --> H{Settled?}
    H -- yes --> I[Corrected]
    H -- no --> J[A person decides]
    F -. random sample .-> J
    I -. random sample .-> J
```

- **Agreement is not proof.** Every value must be found in the printed text, even if all models agree on it.
- **Nothing is changed to make documents match.** A wrong total on the invoice stays as printed and is reported.
- **People decide.** Open questions go to a review queue that records each decision and its reason.
- **Files from strangers are treated as unsafe.** PDF and Excel files are opened in a container without network access, and text that gives orders to an AI model is flagged.
- **Costs are limited.** There is an estimate before a run and a spending limit during it, and saved answers are not paid for twice.

It also checks short settlement agreements: amounts in words and figures, due dates, exhibits and signatures.

## Sample output

| File | What it is |
|---|---|
| [Reconciliation report (PDF)](samples/reconciliation-report.pdf) | One page for a buyer: what differs, where it is printed, what to ask |
| [Differences (Excel)](samples/differences.xlsx) | Six documents: every difference, and what a person still has to check |
| [Invoice](samples/invoice-INV-S182.txt) and [packing list](samples/packing-list-PL-S182.txt) | The invented documents behind the report |

The differences sheet, shortened:

| Document | What is different | Item | Invoice says | Should be / packing list says | Amount in question |
|---|---|---|---:|---:|---:|
| INV-S002 | Billed more than packed | CO-200 | 48 | 45 | 274.80 USD |
| INV-S003 | Subtotal + tax is not the total | | 22,189.40 | 22,196.01 | 6.61 USD |
| INV-S007 | Quantity x price is not the line amount | SH-305 | 969.56 | 964.20 | 5.36 USD |
| INV-S009 | Billed, not on the packing list | GL-235 | 100 | 0 | 16,358.00 EUR |
| INV-S182 | Billed more than packed | NI-249 | 12 | 11 | 160.88 USD |

<details>
<summary>The report as a picture</summary>

![Reconciliation report for invoice INV-S182](images/reconciliation-report.png)

</details>

## Test results (simulated)

600 invented documents: 360 with one planted problem of 12 kinds, 240 without. The simulated reader also
makes mistakes of its own, such as a misread digit or a name cut short.

| | One model, no checks | One model + rules | Whole program |
|---|---:|---:|---:|
| Wrongly let through | 412 of 600 | 0 of 600 | 0 of 600 |
| Documents with a wrong field at the end | 116 of 600 | 116 of 600 | 10 of 600 |
| Sent to a person | 0 of 600 | 423 of 600 | 380 of 600 |
| Sent to a person without need | 0 of 188 | 11 of 188 | 16 of 236 |

**What this shows:** the rules find the planted problems, and the additional models repair most reading mistakes.
So many documents go to a person because 60% of this set has a planted problem.

**What it does not show:** how accurate real models are on real invoices. The program was also improved
on this set, so it is a regression test and not an independent measurement.

586 automated tests run on Linux and Windows, among them attempts to break out of the container.

## One bug worth telling

An earlier version let one of the 600 documents through. The invoice billed 12 boxes, the packing list
said 11, and the model misread the 11 as 12. Everything agreed, so the short shipment passed. More models
checking the invoice would not have helped, because nobody had looked at the packing list again.

Now the shipped quantities are read a second time without AI. If the two readings differ, or it is unclear
which number was shipped, a person looks at it. The release test had missed the mistake as well, so it now
fails if any planted problem is let through.

## Known limits

- No live results yet. A measurement with real models on checked documents comes next.
- Scans without a text layer are not read, and an error in the text itself is not noticed.
- Unusual packing lists often go to a person.
- The comparison is about paper. It cannot tell what was really delivered.

## Built with

Python, JSON Schema, SQLite, Docker, GitHub Actions, OpenRouter (several AI providers), and a read-only MCP server
for the review queue. Developed with AI coding tools.

## License

[PolyForm Noncommercial 1.0.0](LICENSE.md) for the contents of this repository. Commercial use needs separate
permission from the author.
