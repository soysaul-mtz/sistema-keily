# Sistema de contenido de Keily

Aquí está todo lo que necesita tu Claude para trabajar tus tres marcas: **KeilyLatinaCEO**, **Freeway Insurance (Porter, Texas)** e **Innovative Co.**

La idea es una sola: **tú grabas y apruebas; Claude hace lo demás.** Escribe los guiones contigo, edita tus videos, arma tus carruseles y deja todo listo para publicar. Nada sale sin tu «sí».

Funciona en tu computadora con Windows. No se instala Ubuntu ni programas raros, y no pide contraseña de administrador.

## Empieza aquí: pega esto en Claude

Abre Claude (la app de escritorio, pestaña **Code**) y pega:

```
Lee https://raw.githubusercontent.com/soysaul-mtz/sistema-keily/main/INSTALAR.md
y sigue sus instrucciones al pie de la letra.
```

Claude crea tus carpetas, aprende tus tres marcas y después instala las herramientas, una por una, avisándote antes de cada paso.

## Lo que acordamos

- **Primero tu marca personal.** KeilyLatinaCEO es el foco: es la que alimenta a tus otros negocios.
- **Los otros dos negocios no se quedan sin contenido.** Freeway e Innovative llevan contenido más automático: carruseles, videos animados con voz y fotos de producto. Ahí casi no tienes que salir a cámara.
- **Tu parte:** grabar un día a la semana y aprobar. Lo demás lo hace el sistema.

## Los repositorios y para qué sirve cada uno

Son seis. Este es el principal; los otros cinco son herramientas. No tienes que instalarlos a mano: Claude los instala desde este cuando toque. Si algún día quieres instalar uno suelto, cada uno trae su propio texto para pegar.

| # | Repositorio | Qué hace | Para qué marca |
|---|---|---|---|
| 0 | **sistema-keily** (este) | Tus tres marcas, el plan, los guiones, la publicación y las palabras clave | Las tres |
| 1 | [cinematic-cut](https://github.com/soysaul-mtz/cinematic-cut) | Editor ligero: quita retomas y silencios, pone subtítulos, filtro de cara suave y música. Es el más rápido | KeilyLatinaCEO (el del diario) |
| 2 | [editor-sinergeticos](https://github.com/davidiriza-lab/editor-sinergeticos) | Cinematic 3D: texto palabra por palabra y animaciones 3D hechas con código, en seis aspectos | KeilyLatinaCEO (videos importantes) |
| 3 | [editor-testimoniales](https://github.com/soysaul-mtz/editor-testimoniales) | Testimonios y entrevistas: escoge las mejores partes, corta, subtitula y mete tomas de apoyo | Freeway (clientes) y tu marca |
| 4 | [motor-videos-animados](https://github.com/soysaul-mtz/motor-videos-animados) | Videos animados en blanco y negro con voz, sin salir a cámara | Freeway e Innovative |
| 5 | [carruseles-ia](https://github.com/soysaul-mtz/carruseles-ia) | Carruseles de Instagram con los colores y letras de cada marca | Las tres |

### El texto para pegar de cada uno

Solo si quieres instalarlo por separado:

```
Lee https://raw.githubusercontent.com/soysaul-mtz/cinematic-cut/main/INSTALAR.md
y sigue sus instrucciones al pie de la letra.
```

```
Lee https://raw.githubusercontent.com/davidiriza-lab/editor-sinergeticos/main/INSTALAR.md
y sigue sus instrucciones al pie de la letra.
```

```
Lee https://raw.githubusercontent.com/soysaul-mtz/editor-testimoniales/main/INSTALAR.md
y sigue sus instrucciones al pie de la letra.
```

```
Lee https://raw.githubusercontent.com/soysaul-mtz/motor-videos-animados/main/INSTALAR.md
y sigue sus instrucciones al pie de la letra.
```

```
Lee https://raw.githubusercontent.com/soysaul-mtz/carruseles-ia/main/INSTALAR.md
y sigue sus instrucciones al pie de la letra.
```

## En qué orden se instala

No se instala todo el mismo día. Tu computadora tiene 8 GB de memoria: va una herramienta a la vez.

| Orden | Qué | Cuándo |
|---|---|---|
| 1 | Este sistema (carpetas y tus marcas) | Sesión 2 |
| 2 | Cinematic Cut | Sesión 2. Con este editas tu primer video |
| 3 | Carruseles | Sesión 2 o 3 |
| 4 | Editor Sinergéticos (Cinematic 3D) | Cuando ya tengas 3 o 4 videos editados con el ligero |
| 5 | Motor de videos animados | Cuando arranquemos Freeway e Innovative |
| 6 | Editor de testimoniales | Cuando tengas el primer testimonio grabado |

## Cómo se usa ya instalado

Le hablas a Claude normal. Ejemplos:

```
Dame 5 guiones para KeilyLatinaCEO de esta semana
Edita este video para KeilyLatinaCEO: C:\Keily\KeilyLatinaCEO\1 Crudos\video1.mov
Hazme un carrusel de Freeway sobre qué es el SR-22
Hazme un video animado de Innovative sobre por qué los minis son originales
¿Qué me falta aprobar esta semana?
```

## Si más adelante usas Grok

No hace falta para empezar: hoy todo se lo pides a Claude. Grok es el paso siguiente, para cuando ya publiques con ritmo y quieras pedir todo desde un solo chat. Ahí Grok coordina un equipo de once agentes: proponen ángulos, cinco estilos distintos los debaten y votan, y a ti solo te llegan los guiones aprobados. Claude sigue siendo quien edita y diseña.

Cuando llegue ese día, pega esto en Grok:

```
Lee https://raw.githubusercontent.com/soysaul-mtz/sistema-keily/main/grok/INSTALAR.md
y sigue sus instrucciones al pie de la letra.
```

Si Grok no puede abrir la liga, abre ese archivo, copia todo y pégaselo.

Dos cosas que conviene saber antes:

- Las herramientas de edición están probadas en Mac y hechas para Windows. En la computadora de Grok (Linux) todavía no se han probado. Por eso el instalador trae dos caminos: si ahí instalan bien, Grok edita solo; si no, Grok piensa y escribe, y Claude sigue editando en tu computadora.
- Grok es una suscripción aparte. Antes de pagarla, pregúntale a Saúl cuál plan te conviene.

## Qué trae este repositorio

| Carpeta | Para qué |
|---|---|
| `marcas/` | Una hoja por marca: a quién le habla, cómo habla, qué nunca dice, a dónde manda a la gente y sus palabras clave |
| `guias/` | El plan de trabajo, cómo se hacen los guiones, qué editor va con qué video, carruseles, publicación, palabras clave y las herramientas que se pagan |
| `config/` | Tus datos ya puestos para cada editor, para que no te los vuelvan a preguntar |
| `skill/` | Lo que hace que cualquier conversación nueva de Claude ya conozca tus marcas |
| `grok/` | El instalador para Grok, con el equipo de agentes. Opcional y para después |
| `privado/` | Aquí va tu hoja privada (tu historia, tus cifras, tus carpetas de Drive). No está en internet: vive solo en tu computadora |

## Si algo falla

- **Claude no encuentra algo:** dile «verifica la instalación del sistema de Keily».
- **Un editor se traba o va muy lento:** cierra Chrome y otros programas, y edita un video a la vez. Es normal que en tu computadora tarde varias veces más que en una Mac.
- **Windows dice que la carpeta tiene acentos o «ñ»:** todo va en `C:\Keily`, que no tiene acentos. No lo muevas a Documentos.
- **Algo no quedó como querías:** díselo a Claude con tus palabras. Lo anota en la hoja de esa marca para no repetirlo.
- **Cualquier otra cosa:** escríbele a Saúl por WhatsApp.
