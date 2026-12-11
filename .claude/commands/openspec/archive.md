---
name: OpenSpec: Archive
description: Archivar un cambio OpenSpec desplegado y actualizar las specs.
category: OpenSpec
tags: [openspec, archive]
---
**Pasos**
1. Confirma el `change-id` (con `openspec list` si es necesario).
2. Ejecuta `openspec archive <id> --yes`.
3. Revisa que las specs destino se actualizaron y que el cambio quedó en `changes/archive/`.
4. Ejecuta `openspec validate --strict`.
