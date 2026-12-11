[Deutsch](DE-PDF-Format) · [English](EN-PDF-Format) · [Wiki / Home](Home)

# PDF cartridge specification

A playable PDF is an ordinary PDF document containing an embedded native JSON cartridge. The exporter uses ReportLab for visible pages and pypdf for the `cart.p16` attachment.

```mermaid
flowchart TD
    A[Native cartridge] --> B[JSON attachment cart.p16]
    A --> C[Cover manual assets code]
    B --> D[PDF]
    C --> D
    D --> E[PDF reader: read]
    D --> F[PY16: load attachment]
```

The loader searches attachments for a name ending in `.p16` (case-insensitive), checks the JSON prefix and hands data to the native loader. Ordinary PDFs without a cartridge attachment are not playable. A PDF viewer does not run the cartridge as a PY16 game.

## Export and review

1. Run `python -m pip install 'py-16[pdf]'` in the appropriate venv (or use extras from the local installation).
2. F7: edit title, author, cover, style and manual images. Save with F5 or Ctrl+S in the PDF editor.
3. Open the PDF in a viewer and inspect its attachment in a copy. Then test the trusted cart in PY16.
4. Review code, metadata, licensing and external files. PDF is neither a sandbox nor copy protection.

The inspected export/import code uses fixed temporary filenames under `/tmp`; concurrent processes and platforms without this path have not been verified as reliable. Do not execute unreviewed PDFs from unknown sources.

[Code and PDF editor](EN-Code-PDF-Editor) · [Cartridge format](EN-Cartridge-Format) · [Source: cart_pdf.py](https://github.com/ProfPlanloz/py16/blob/main/py16/cart_pdf.py).
