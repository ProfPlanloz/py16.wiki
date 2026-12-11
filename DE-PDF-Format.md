[Deutsch](DE-PDF-Format) · [English](EN-PDF-Format) · [Wiki / Home](Home)

# PDF-Cartridge-Spezifikation

Eine spielbare PDF ist ein reguläres PDF-Dokument mit einer eingebetteten nativen JSON-Cartridge. Der Exporter verwendet ReportLab für die sichtbaren Seiten und pypdf für das Attachment `cart.p16`.

```mermaid
flowchart TD
    A[Native Cartridge] --> B[JSON Attachment cart.p16]
    A --> C[Cover Handbuch Assets Code]
    B --> D[PDF]
    C --> D
    D --> E[PDF Reader: lesen]
    D --> F[PY16: Attachment laden]
```

Der Loader durchsucht die Attachments nach einem Namen mit `.p16` (Groß-/Kleinschreibung egal), prüft den JSON-Anfang und übergibt die Daten an den nativen Loader. Beliebige PDFs ohne Attachment sind nicht spielbar. Ein PDF-Viewer führt die Cartridge nicht als PY16-Spiel aus.

## Export und Kontrolle

1. `python -m pip install 'py-16[pdf]'` im passenden venv (alternativ Extras der lokalen Installation).
2. F7: Titel, Autor, Cover, Stil und Handbuchbilder bearbeiten. F5 oder Ctrl+S im PDF-Editor speichern.
3. PDF im Viewer öffnen und Attachment in einer Kopie kontrollieren. Danach vertrauenswürdigen Cart in PY16 testen.
4. Code, Metadaten, Lizenz und externe Dateien prüfen. Das PDF ist weder Sandbox noch Kopierschutz.

Der geprüfte Export/Import verwendet feste temporäre Dateinamen unter `/tmp`; parallele Prozesse und Plattformen ohne diesen Pfad sind daher nicht als zuverlässig verifiziert. PDF-Dateien aus fremden Quellen nicht ungeprüft ausführen.

[Code und PDF-Editor](DE-Code-PDF-Editor) · [Cartridge-Format](DE-Cartridge-Format) · [Quelle: cart_pdf.py](https://github.com/ProfPlanloz/py16/blob/main/py16/cart_pdf.py).
