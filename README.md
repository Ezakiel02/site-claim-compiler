# Site Claim Compiler

A lightweight, client-side web app for site engineers and field teams to compile out-of-pocket expenses (materials, equipment, tools, site food, transport) with labeled receipt images and export a ready-to-submit multi-page A4 PDF reimbursement report in **RM**.

**Live App:** https://ezakiel02.github.io/site-claim-compiler/

## Features

- **Claim Entry & Receipt Upload**: Enter claim title, category, date, description, amount (**RM**), and attach one or more receipt images (with drag-and-drop and 90° rotate).
- **Automatic Labeling**: Every claim is auto-labeled (`C-01`, `C-02`, `C-03`, ...) and stays in sync when reordering, editing, or deleting items.
- **Multi-Page Compiled Output**:
  - **Page 1**: Reimbursement summary table with labels, page references, RM amounts, category subtotals, total overall claim, and an optional approval/signature block.
  - **Page 2+**: Labeled receipt attachments (1 or 2 per page) showing each item's label and claimed RM amount for easy verification against Page 1.
- **Direct PDF Download & Print**: Generates a real multi-page A4 `.pdf` directly in the browser (no backend required; all data stays locally on your device).
