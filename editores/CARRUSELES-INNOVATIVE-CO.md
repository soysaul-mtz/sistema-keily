# Carruseles de Innovative Co. · instrucciones fijas para Claude

Vas a dejar aprobado el estilo de los carruseles de **Innovative Co.**, una de las tres marcas de Keily Midence, y a hacer con ella su primer carrusel. Ella **no es técnica**: háblale simple y una cosa a la vez. **Sus datos ya están escritos: no se los vuelvas a preguntar.**

## 1. Lo que tiene que estar instalado

| Qué | Dónde | Si falta |
|---|---|---|
| El sistema de Keily | `C:\Keily\sistema` | Sigue `https://raw.githubusercontent.com/soysaul-mtz/sistema-keily/main/INSTALAR.md` |
| Los editores | `C:\editores-ia` | Sigue `https://raw.githubusercontent.com/soysaul-mtz/editores-ia/main/INSTALAR.md` |

Si los editores ya están, corre la prueba de carruseles: el comando de `verificar` con `carruseles` al final. Tiene que salir la muestra de 3 imágenes.

## 2. Trae los datos de la marca

Desde `C:\editores-ia`, con `PY` = `.venv\Scripts\python.exe`:

1. Si `C:\editores-ia\marcas\innovative-co` no existe, copia ahí la carpeta completa `C:\Keily\sistema\editores\innovative-co`. Si ya existe, no la pises.
2. Si `C:\editores-ia\carruseles\marcas\innovative-co` no existe: `PY carruseles\nuevo.py marca innovative-co`.
3. `PY marca.py usar innovative-co`

## 3. Lee antes de seguir

- `C:\editores-ia\CREAR-CARRUSELES-DE-MARCA.md`, `C:\editores-ia\carruseles\CLAUDE.md` y, completa, `C:\editores-ia\carruseles\guia\DISENO-CARRUSELES.md`.
- `C:\Keily\sistema\marcas\innovative-co.md` y `C:\Keily\sistema\guias\4-CARRUSELES.md`.
- `C:\editores-ia\marcas\innovative-co\ESTILO.md` y `CORRECCIONES.md`.
- Si existe, `C:\Keily\sistema\privado\ficha-privada.md`: ahí está la liga a sus logos, colores y letras oficiales.

## 4. Sigue `CREAR-CARRUSELES-DE-MARCA.md` desde el paso 3

Llena la ficha `C:\editores-ia\carruseles\marcas\innovative-co\ficha.md` con lo que ya está escrito de esta marca. Pregúntale, en un solo mensaje, solo lo que de verdad falte.

### Lo propio de esta marca

- Su foto: a veces, como la fundadora. Lo principal es el producto.
- **Fotos reales del producto.** Pídele de 4 a 8 fotos de uno o dos perfumes que tenga disponibles. Nunca un producto generado ni alterado con IA.
- Colores: crema y lila con acento lima; negros y grises para la línea masculina. Los valores exactos salen de sus archivos oficiales (la liga está en su hoja privada).
- El nombre de cada perfume va tal como viene en la caja, y sus notas se toman de la marca oficial.
- Cuántos: 2 a la semana, entre carruseles y videos de producto.
- Cierre: «Encuéntralos en www.innovativeco.store.»
- Nunca: precios sin confirmar para esa pieza, ni parecer socio oficial de las marcas de perfume.
- Tema sugerido para la muestra: «Por qué minis», con un producto que sí tenga.

## 5. Al terminar

1. La ficha con el estado `APROBADA` y la fecha.
2. En `C:\editores-ia\marcas\innovative-co\ESTILO.md`, el renglón «Carrusel» confirmado.
3. Su primer carrusel completo, con las imágenes finales también en `C:\Keily\Innovative Co\3 Carruseles` y el texto de la publicación en un archivo junto a ellas.
4. Si todavía no existe la skill de la marca: `PY marca.py skill innovative-co`.
5. Dile a Keily cómo pedir el siguiente: «Hazme un carrusel de Innovative Co. sobre [tema]».

No publiques ni programes nada: ella publica. Las otras marcas se hacen en otra conversación, cada una con su archivo.
