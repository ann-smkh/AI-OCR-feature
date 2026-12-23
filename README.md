# AI-OCR-feature

A clickable prototype that adds **AI OCR**, creating an order from a document, to the existing DKV Cockpit order management (TMS).

The order creation form is not redesigned. The AI flow sits on top of the current Orders overview and New order form, so the team can ship it fast.

## The flow

1. **Orders overview:** the user clicks **Create new order**.
2. **New order:** a banner offers **Create from document** or **Fill in manually**.
3. **Upload:** the user drags in a PDF, JPG, PNG or .eml file (max 10 MB) and clicks **Extract order data**.
4. **Extraction:** a progress screen shows the steps and the elapsed time. The user can cancel and fill in the order manually.
5. **Review:** the form is prefilled. Fields the AI couldn't fill are highlighted with an "n of N" chip, and a banner shows how many fields still need attention.
6. **Source document:** a side panel shows the original file with zoom controls (100–300%). PDFs are drawn with PDF.js, loaded from a CDN. Emails (.eml) show the sender, subject, date and text. Attachments are not read, a note asks to upload the PDF separately. Try it with `docs/test-files/transport_order.eml`.
7. **Save order:** this is enabled once every required field is filled. The new order shows up in the list with a success toast.

## Language

The interface switches between English and German: user menu (top right) → **Language** → **Save**. The choice is remembered in the browser. German strings live in the `DE` dictionary in `prototype/index.html`, split into wording taken from the live product and proposed wording that still needs a review.

## Run it locally

No build step is needed. The prototype is a single HTML file.

```bash
cd prototype
python3 -m http.server 5173
```

Then open http://localhost:5173.

You can upload any PDF or image. The extracted data is mocked from the test document `54_EN_ftl.pdf`.

## Structure

| Path | What it is |
|---|---|
| `prototype/index.html` | The prototype: HTML, CSS and JS in one file |
| `prototype/assets/` | DKV logo |
| `docs/ai-ocr-flow-analysis.md` | Analysis of the AI OCR flow and the decisions made for the prototype |
| `docs/existing-ui.md` | Notes on the existing DKV Cockpit UI the prototype reproduces |
