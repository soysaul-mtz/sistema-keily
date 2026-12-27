# Editor de Innovative Co. · instrucciones fijas para Claude

Vas a dejar listo el editor de **Innovative Co.**, una de las tres marcas de Keily Midence. Ella **no es técnica**: háblale simple, una cosa a la vez, y no le pidas que abra archivos ni la Terminal. **Sus datos ya están escritos: no se los vuelvas a preguntar.**

## 1. Lo que tiene que estar instalado

| Qué | Dónde | Si falta |
|---|---|---|
| El sistema de Keily | `C:\Keily\sistema` | Sigue `https://raw.githubusercontent.com/soysaul-mtz/sistema-keily/main/INSTALAR.md` |
| Los editores | `C:\editores-ia` | Sigue `https://raw.githubusercontent.com/soysaul-mtz/editores-ia/main/INSTALAR.md` |

Si los editores ya están, corre su prueba rápida (`verificar`, paso 4 de su `INSTALAR.md`). Con un ✗ no sigas: arréglalo primero.

Si `C:\Keily\sistema\editores` no existe, el sistema de Keily está desactualizado: vuelve a correr el paso 2 de su `INSTALAR.md` (se actualiza encima, sin tocar su hoja privada).

Su computadora tiene 8 GB de memoria: **un proceso pesado a la vez** y con el navegador cerrado.

## 2. Trae los datos de la marca

Desde `C:\editores-ia`, con `PY` = `.venv\Scripts\python.exe`:

1. Si `C:\editores-ia\marcas\innovative-co` **no existe**, copia ahí la carpeta completa `C:\Keily\sistema\editores\innovative-co`. Si ya existe, no la pises: puede tener un estilo aprobado.
2. Si `C:\editores-ia\carruseles\marcas\innovative-co` no existe: `PY carruseles\nuevo.py marca innovative-co`.
3. `PY marca.py usar innovative-co`

## 3. Lee antes de seguir

- `C:\editores-ia\CLAUDE.md` y `C:\editores-ia\CREAR-EDITOR-DE-MARCA.md`, completos.
- `C:\editores-ia\marcas\innovative-co\ESTILO.md`: ya trae quién es la marca, qué motor hace cada pieza y sus reglas fijas.
- `C:\Keily\sistema\marcas\innovative-co.md` y, si existe, `C:\Keily\sistema\privado\ficha-privada.md`.

## 4. Sigue `CREAR-EDITOR-DE-MARCA.md` desde el final del paso 3

Los pasos 1, 2 y 3 de ese archivo ya están hechos con lo de arriba. Empieza enseñándole a Keily, en una pantalla, lo que dice su `ESTILO.md` (la marca en una mirada y qué motor hace cada pieza) y espera su «sí» o sus correcciones. Después haz la muestra, corrige hasta que apruebe y deja fijo el estilo, tal como dice ese archivo.

### La muestra de esta marca

Esta marca casi no lleva cámara: el producto es el protagonista. Lo que más va a usar son carruseles (se aprueban con `CARRUSELES-INNOVATIVE-CO.md`) y videos de producto.

- La muestra se hace con **tomas reales de uno de sus perfumes**: pídele de 3 a 6 clips cortos del mismo producto, grabados con el iPhone, en `C:\Keily\Innovative Co\1 Crudos`.
- Motor de la muestra: `cinematic-cut/`, **sin subtítulos**: corte limpio, poco texto, y el cierre con el logo oficial y `www.innovativeco.store` sin tapar el producto.
- Si las tomas no traen voz, no hay nada que transcribir: arma el corte con las tomas en el orden que ella apruebe en el plan.
- Nunca se retoca el producto ni se genera con IA. Solo se muestra un perfume que tiene disponible.
- Los videos animados de esta marca son para explicar (por ejemplo, qué es un eau de parfum) y necesitan su cuenta de voz. No son parte de esta muestra.

### Lo que falta y solo ella puede dar

- **Color de la marca:** sale de sus archivos oficiales. Pídele el archivo o la liga; no lo inventes.
- **Música:** todavía no tiene canciones con licencia. Los videos salen con su voz y efectos de sonido. No uses canciones comerciales.

## 5. Al terminar

1. `ESTILO.md` con el estado `APROBADO` y la fecha, y la muestra aprobada copiada en la carpeta de la marca.
2. `PY marca.py skill innovative-co`: deja la skill `editor-innovative-co`.
3. La muestra terminada, también en `C:\Keily\Innovative Co\2 Editados`.
4. Dile a Keily, en pocas líneas: que el editor de Innovative Co. ya quedó; que de ahí en adelante solo dice «Edita este video para Innovative Co.» y la ruta; y qué le falta a ella, si falta algo.

No publiques nada. Las otras marcas se hacen en otra conversación, cada una con su archivo.
