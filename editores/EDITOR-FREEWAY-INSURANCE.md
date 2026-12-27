# Editor de Freeway Insurance · instrucciones fijas para Claude

Vas a dejar listo el editor de **Freeway Insurance**, una de las tres marcas de Keily Midence. Ella **no es técnica**: háblale simple, una cosa a la vez, y no le pidas que abra archivos ni la Terminal. **Sus datos ya están escritos: no se los vuelvas a preguntar.**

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

1. Si `C:\editores-ia\marcas\freeway-insurance` **no existe**, copia ahí la carpeta completa `C:\Keily\sistema\editores\freeway-insurance`. Si ya existe, no la pises: puede tener un estilo aprobado.
2. Si `C:\editores-ia\carruseles\marcas\freeway-insurance` no existe: `PY carruseles\nuevo.py marca freeway-insurance`.
3. `PY marca.py usar freeway-insurance`

## 3. Lee antes de seguir

- `C:\editores-ia\CLAUDE.md` y `C:\editores-ia\CREAR-EDITOR-DE-MARCA.md`, completos.
- `C:\editores-ia\marcas\freeway-insurance\ESTILO.md`: ya trae quién es la marca, qué motor hace cada pieza y sus reglas fijas.
- `C:\Keily\sistema\marcas\freeway-insurance.md` y, si existe, `C:\Keily\sistema\privado\ficha-privada.md`.

## 4. Sigue `CREAR-EDITOR-DE-MARCA.md` desde el final del paso 3

Los pasos 1, 2 y 3 de ese archivo ya están hechos con lo de arriba. Empieza enseñándole a Keily, en una pantalla, lo que dice su `ESTILO.md` (la marca en una mirada y qué motor hace cada pieza) y espera su «sí» o sus correcciones. Después haz la muestra, corrige hasta que apruebe y deja fijo el estilo, tal como dice ese archivo.

### La muestra de esta marca

Esta marca casi no lleva cámara. Lo que más va a usar son carruseles (se aprueban con `CARRUSELES-FREEWAY-INSURANCE.md`) y videos animados.

- **Si Keily ya tiene su cuenta de voz (ElevenLabs) conectada:** la muestra es un video animado corto con `videos-animados/`, sobre una de las dudas que más le hacen en la oficina. El guion se le enseña en el chat y se espera su «sí» antes de generar la voz, porque la voz gasta créditos.
- **Si todavía no la tiene:** dilo tal cual. Enséñale la muestra sin voz (el guion aprobado, la hoja de cuadros con `PY v.py cuadros` y una parte armada) y deja el estilo como «SIN APROBAR» en videos animados hasta que exista la voz. No la sustituyas por otra cosa.
- Antes de escribir cualquier guion, pregúntale las **cinco dudas que más le hacen en la oficina** si todavía no están anotadas en `marcas\freeway-insurance.md`, y anótalas ahí.
- Cada dato del guion lleva su fuente confirmada. Ninguna promesa de precio, ahorro, cobertura o aprobación.

### Lo que falta y solo ella puede dar

- **Color de la marca:** sale de sus archivos oficiales. Pídele el archivo o la liga; no lo inventes.
- **Música:** todavía no tiene canciones con licencia. Los videos salen con su voz y efectos de sonido. No uses canciones comerciales.

## 5. Al terminar

1. `ESTILO.md` con el estado `APROBADO` y la fecha, y la muestra aprobada copiada en la carpeta de la marca.
2. `PY marca.py skill freeway-insurance`: deja la skill `editor-freeway-insurance`.
3. La muestra terminada, también en `C:\Keily\Freeway Insurance\2 Editados`.
4. Dile a Keily, en pocas líneas: que el editor de Freeway Insurance ya quedó; que de ahí en adelante solo dice «Edita este video para Freeway Insurance» y la ruta; y qué le falta a ella, si falta algo.

No publiques nada. Las otras marcas se hacen en otra conversación, cada una con su archivo.
