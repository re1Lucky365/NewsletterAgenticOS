---
description: Rigenera esclusivamente l'immagine di copertina (assets/cover.png) tramite Nano Banana MCP senza toccare i testi
---

# /cover Workflow

Leggi ed esegui attentamente le istruzioni operative descritte in [agents/05_art_director.md](../../agents/05_art_director.md).
1. Estrai la metafora visiva e formula un prompt alternativo in inglese secondo `config/visual_style.md` rispettando il mood della nesletter definito in `config/style_guide.md`.
2. Genera l'immagine con aspect ratio 16:9 con Nano Banana MCP (o tool nativo).
3. Salva in `drafts/issue-NN/assets/cover.png` e aggiorna `metadata.json`.
