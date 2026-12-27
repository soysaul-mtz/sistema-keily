# Los editores de Keily

Para Claude: Keily tiene tres marcas y **cada una tiene su propio editor**. Los motores son los mismos para las tres y viven en `C:\editores-ia` (repositorio `soysaul-mtz/editores-ia`, una sola instalación). Aquí está lo de cada marca.

| Archivo | Qué deja listo |
|---|---|
| `EDITOR-KEILYLATINACEO.md` | El editor de video de su marca personal (ella a cámara) |
| `EDITOR-FREEWAY-INSURANCE.md` | El editor de video de la franquicia de seguros (casi todo sin cámara) |
| `EDITOR-INNOVATIVE-CO.md` | El editor de video de la tienda de perfumes (el producto es el protagonista) |
| `CARRUSELES-KEILYLATINACEO.md` | El estilo de carruseles de su marca personal y su primer carrusel |
| `CARRUSELES-FREEWAY-INSURANCE.md` | El estilo de carruseles de la franquicia y su primer carrusel |
| `CARRUSELES-INNOVATIVE-CO.md` | El estilo de carruseles de la tienda y su primer carrusel |

Son instrucciones fijas: se sigue **una por conversación**, al pie de la letra.

Las tres carpetas (`keilylatinaceo/`, `freeway-insurance/`, `innovative-co/`) son los datos de cada marca, ya llenos: `kit.json`, `animados.json`, `ESTILO.md` y `CORRECCIONES.md`. Cada archivo de instrucciones dice cuándo copiarlas a `C:\editores-ia\marcas\`. **Una vez copiada, la que manda es la copia de `C:\editores-ia\marcas\<marca>`:** ahí queda el estilo aprobado y ahí se anotan las correcciones. Estas de aquí son solo el punto de partida y no se vuelven a copiar encima.

Notas:

- `cta` va vacío a propósito: todavía no hay ninguna palabra clave funcionando (`guias/6-PALABRAS-CLAVE.md`).
- El color de cada marca no viene puesto: se saca de sus archivos oficiales la primera vez.
- `musica` va vacío: todavía no tiene música con licencia.
- `piel` es el retoque aprobado, muy sutil. No se sube.
- `cambia` corrige palabras que el texto automático suele escribir mal. Se va llenando con el uso.
