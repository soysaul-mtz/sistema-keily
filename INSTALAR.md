# Instalar el sistema de contenido de Keily · instrucciones para Claude

Vas a dejar listo el sistema de contenido de **Keily Midence** en su computadora. Ella **no es técnica**: háblale simple («estoy creando tus carpetas, es un minuto»), avísale antes de cada ventana de permiso («te va a salir una ventana, elige Permitir») y no le pidas que abra la Terminal ni que edite archivos. Una cosa a la vez: no le mandes todo junto. Cada paso termina con algo que ella pueda ver.

Sus datos ya están en este repositorio (`marcas/`, `editores/`). **No se los vuelvas a preguntar.** Pregunta solo lo que este archivo dice que se pregunta.

## 1. Revisa la compu

| | Lo esperado |
|---|---|
| Sistema | Windows 11 de 64 bits |
| Memoria | 8 GB (procesador i3): **un solo proceso pesado a la vez** |
| Disco | 10 GB libres o más para todo el sistema. Compruébalo |
| Navegador | Microsoft Edge (ya viene) o Chrome |

Si quedan menos de 10 GB libres, dilo y ayúdale a liberar espacio antes de seguir. **No** hace falta Ubuntu ni WSL, ni permisos de administrador, ni ningún otro programa.

Si la computadora no es Windows (por ejemplo una Mac), todo funciona igual: cambia `C:\Keily` por `~/Keily` y `C:\editores-ia` por `~/editores-ia`, y usa los comandos de Mac del instalador de los editores.

## 2. Baja este sistema

En PowerShell:

```
$d = "C:\Keily\sistema"; New-Item -ItemType Directory -Force $d | Out-Null
curl.exe -L https://github.com/soysaul-mtz/sistema-keily/archive/refs/heads/main.tar.gz -o "$env:TEMP\sistema-keily.tar.gz"
tar -xzf "$env:TEMP\sistema-keily.tar.gz" --strip-components 1 -C $d
```

Va en `C:\Keily` a propósito: es una ruta sin acentos ni espacios, y los editores lo necesitan así en Windows. No la pongas en Documentos ni en el Escritorio.

Para **actualizar** se corre lo mismo encima. No toca `privado/` ni las carpetas de trabajo.

## 3. Crea sus carpetas de trabajo

```
C:\Keily\
  sistema\                 este repositorio
  KeilyLatinaCEO\          1 Crudos · 2 Editados · 3 Carruseles · 4 Guiones · 5 Publicado
  Freeway Insurance\       1 Crudos · 2 Editados · 3 Carruseles · 4 Guiones · 5 Publicado
  Innovative Co\           1 Crudos · 2 Editados · 3 Carruseles · 4 Guiones · 5 Publicado
```

Créalas tú. Al terminar, ábrele `C:\Keily` en el Explorador para que las vea y dile: «en "1 Crudos" dejas lo que grabas; en "2 Editados" te dejo lo terminado».

Ella graba con iPhone y quiere usar Google Drive. Si ya tiene Google Drive para escritorio, ofrécele después (no ahora) sincronizar `C:\Keily` con su Drive. Si no lo tiene, no lo instales hoy: los crudos pasan por la app de Drive del celular o por cable.

## 4. Deja la skill

Copia `skill\SKILL.md` a `%USERPROFILE%\.claude\skills\sistema-keily\SKILL.md` y agrégale al final esta línea, con la ruta real:

```
> Carpeta del sistema: `C:\Keily\sistema`. Carpetas de trabajo: `C:\Keily\<marca>`.
```

Con eso, cualquier conversación nueva ya conoce sus tres marcas.

## 5. Su hoja privada

Hay datos que no están en internet a propósito: su historia, sus cifras, sus carpetas de Drive con logos y sus datos de contacto. Van en `C:\Keily\sistema\privado\`.

- **Si Saúl le pasó el archivo «Ficha privada - Keily.md»:** pídele que lo arrastre al chat y guárdalo como `privado\ficha-privada.md`. Listo.
- **Si no lo tiene:** crea `privado\ficha-privada.md` a partir de `privado\LEEME.md`, que trae las preguntas. Házselas en un solo mensaje, con palabras simples, y dile que puede contestar con un audio transcrito o por partes.

Nunca copies lo de `privado/` a ningún lugar fuera de su computadora.

## 6. Instala los editores (una sola instalación)

Todos los editores y los carruseles vienen en **un solo repositorio**, con una sola instalación: `C:\editores-ia`. Lee y sigue al pie de la letra:

```
https://raw.githubusercontent.com/soysaul-mtz/editores-ia/main/INSTALAR.md
```

Con estos cambios para Keily:

- **La voz completa (1.6 GB) no se baja.** Con 8 GB de memoria se trabaja con la ligera. Ofrécela solo si el texto de sus videos sale con muchos errores.
- Corre solo la **prueba rápida** (`verificar`). Las pruebas de Cinematic 3D, testimoniales y videos animados se corren la primera vez que se use cada uno, una a la vez.
- Cierra el navegador y lo que no se use antes de instalar, y avísale cuánto puede tardar.
- **Si ya tenía instalados los editores sueltos** en `C:\Keily\herramientas` (Cinematic Cut, carruseles u otro), esta carpeta los reemplaza. No borres la carpeta vieja sin preguntarle: si tiene proyectos o carruseles suyos ahí, se quedan donde están. Sus skills viejas sí se quitan, con su permiso, para que no choquen.
- Si un paso marca ✗, lee el mensaje: dice qué hacer. Si no se resuelve en dos intentos, detente, explícale en una línea qué pasó y dile que le mande a Saúl una captura. No improvises instalando otras cosas.

## 7. Crea el editor de su primera marca

Cada marca de Keily tiene **su propio editor**: sus datos, su estilo aprobado y sus reglas. Son tres, y se hace **uno por conversación**. Hoy solo el primero:

```
C:\Keily\sistema\editores\EDITOR-KEILYLATINACEO.md
```

Léelo y síguelo al pie de la letra. Termina con una muestra hecha con un video suyo, aprobada por ella. Ese video es la prueba de que el sistema funciona. No tiene que ser perfecto: el acuerdo es «primero publicado, después perfecto», con dos rondas de correcciones como máximo.

Los demás se hacen después, cada uno en una conversación nueva. El orden que conviene:

| Orden | Archivo en `C:\Keily\sistema\editores\` | Cuándo |
|---|---|---|
| 1 | `EDITOR-KEILYLATINACEO.md` | Hoy |
| 2 | `CARRUSELES-KEILYLATINACEO.md` | Sesión 2 o 3 |
| 3 | `CARRUSELES-FREEWAY-INSURANCE.md` | Cuando arranque Freeway |
| 4 | `CARRUSELES-INNOVATIVE-CO.md` | Cuando arranque Innovative, con fotos reales del producto |
| 5 | `EDITOR-INNOVATIVE-CO.md` | Cuando tenga tomas de producto |
| 6 | `EDITOR-FREEWAY-INSURANCE.md` | Cuando tenga su cuenta de voz para los videos animados |

No le enseñes dos estilos el mismo día.

## 8. Cierra

Dile, en pocas líneas:

- que ya quedó instalado y dónde están sus carpetas;
- cómo se usa: «Dame guiones para KeilyLatinaCEO», «Edita este video», «Hazme un carrusel de Freeway»;
- qué falta y cuándo toca (lo que sigue en la tabla del paso 7);
- que nada se publica sin que ella lo apruebe.

Antes de trabajar cualquier contenido, lee `CLAUDE.md`, la hoja de la marca en `marcas/` y la guía que toque en `guias/`.
