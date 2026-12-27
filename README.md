# Sistema de contenido de Keily

Aquí está todo lo que necesita tu Claude para trabajar tus tres marcas: **KeilyLatinaCEO**, **Freeway Insurance (Porter, Texas)** e **Innovative Co.**

La idea es una sola: **tú grabas y apruebas; Claude hace lo demás.** Escribe los guiones contigo, edita tus videos, arma tus carruseles y deja todo listo para publicar. Nada sale sin tu «sí».

Funciona en tu computadora con Windows. No se instala Ubuntu ni programas raros, y no pide contraseña de administrador.

## Lo que acordamos

- **Primero tu marca personal.** KeilyLatinaCEO es el foco: es la que alimenta a tus otros negocios.
- **Los otros dos negocios no se quedan sin contenido.** Freeway e Innovative llevan contenido más automático: carruseles, videos animados con voz y fotos de producto. Ahí casi no tienes que salir a cámara.
- **Tu parte:** grabar un día a la semana y aprobar. Lo demás lo hace el sistema.

## Son dos repositorios

| Repositorio | Qué trae |
|---|---|
| **sistema-keily** (este) | Tus tres marcas, el plan de la semana, los guiones, la publicación, las palabras clave y las instrucciones de cada uno de tus editores |
| [editores-ia](https://github.com/soysaul-mtz/editores-ia) | Los cinco motores, con una sola instalación: Cinematic Cut, Cinematic 3D, testimoniales, videos animados y carruseles |

No tienes que instalar el segundo a mano: Claude lo instala desde este.

## Los textos para pegar

Abre Claude (la app de escritorio, pestaña **Code**), empieza una conversación nueva y pega el texto que toque. **Uno por conversación**, en este orden.

### 1. Instalar todo (solo la primera vez)

```
Lee https://raw.githubusercontent.com/soysaul-mtz/sistema-keily/main/INSTALAR.md
y sigue sus instrucciones al pie de la letra.
```

Crea tus carpetas, aprende tus tres marcas, instala los editores y hace contigo el editor de tu marca personal, con una muestra de un video tuyo.

### 2. El editor de cada marca

Cada marca tiene su propio editor: una vez que apruebas cómo se ve, todos tus videos de esa marca salen así.

**KeilyLatinaCEO** (tu marca personal; si ya lo hiciste en el paso 1, no hace falta repetirlo)

```
Lee https://raw.githubusercontent.com/soysaul-mtz/sistema-keily/main/editores/EDITOR-KEILYLATINACEO.md
y sigue sus instrucciones al pie de la letra.
```

**Freeway Insurance** (seguros)

```
Lee https://raw.githubusercontent.com/soysaul-mtz/sistema-keily/main/editores/EDITOR-FREEWAY-INSURANCE.md
y sigue sus instrucciones al pie de la letra.
```

**Innovative Co.** (perfumes)

```
Lee https://raw.githubusercontent.com/soysaul-mtz/sistema-keily/main/editores/EDITOR-INNOVATIVE-CO.md
y sigue sus instrucciones al pie de la letra.
```

### 3. Los carruseles de cada marca

**KeilyLatinaCEO**

```
Lee https://raw.githubusercontent.com/soysaul-mtz/sistema-keily/main/editores/CARRUSELES-KEILYLATINACEO.md
y sigue sus instrucciones al pie de la letra.
```

**Freeway Insurance**

```
Lee https://raw.githubusercontent.com/soysaul-mtz/sistema-keily/main/editores/CARRUSELES-FREEWAY-INSURANCE.md
y sigue sus instrucciones al pie de la letra.
```

**Innovative Co.**

```
Lee https://raw.githubusercontent.com/soysaul-mtz/sistema-keily/main/editores/CARRUSELES-INNOVATIVE-CO.md
y sigue sus instrucciones al pie de la letra.
```

## En qué orden conviene

No se hace todo el mismo día. Tu computadora tiene 8 GB de memoria: va una cosa a la vez.

| Orden | Qué | Qué necesitas tener a la mano |
|---|---|---|
| 1 | Instalar todo y el editor de KeilyLatinaCEO | Un video tuyo sin editar, de 30 a 60 segundos |
| 2 | Carruseles de KeilyLatinaCEO | Tu foto de perfil y tu logo |
| 3 | Carruseles de Freeway | El logo oficial de la franquicia y las dudas que más te hacen en la oficina |
| 4 | Carruseles de Innovative | Fotos reales de uno o dos perfumes que tengas disponibles |
| 5 | Editor de Innovative | De 3 a 6 tomas cortas de un perfume |
| 6 | Editor de Freeway | Tu cuenta de voz para los videos animados (pregúntale a Saúl antes de pagarla) |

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

No hace falta para empezar: hoy todo se lo pides a Claude. Grok es el paso siguiente, para cuando ya publiques con ritmo y quieras pedir todo desde un solo chat, también cuando no estés en tu computadora. Ahí Grok coordina un equipo de once agentes: proponen ángulos, cinco estilos distintos los debaten y votan, y a ti solo te llegan los guiones aprobados. Grok instala los mismos editores y carruseles en su computadora y Claude sigue siendo quien edita y diseña.

Cuando llegue ese día, pega esto en Grok:

```
Lee https://raw.githubusercontent.com/soysaul-mtz/sistema-keily/main/grok/INSTALAR.md
y sigue sus instrucciones al pie de la letra.
```

Si Grok no puede abrir la liga, abre ese archivo, copia todo y pégaselo.

Grok es una suscripción aparte. Antes de pagarla, pregúntale a Saúl cuál plan te conviene.

## Qué trae este repositorio

| Carpeta | Para qué |
|---|---|
| `marcas/` | Una hoja por marca: a quién le habla, cómo habla, qué nunca dice, a dónde manda a la gente y sus palabras clave |
| `guias/` | El plan de trabajo, cómo se hacen los guiones, qué editor va con qué video, carruseles, publicación, palabras clave y las herramientas que se pagan |
| `editores/` | Las instrucciones para crear el editor y los carruseles de cada marca, con tus datos ya puestos para que no te los vuelvan a preguntar |
| `skill/` | Lo que hace que cualquier conversación nueva de Claude ya conozca tus marcas |
| `grok/` | El instalador para Grok, con el equipo de agentes. Opcional y para después |
| `privado/` | Aquí va tu hoja privada (tu historia, tus cifras, tus carpetas de Drive). No está en internet: vive solo en tu computadora |

## Si algo falla

- **Claude no encuentra algo:** dile «verifica la instalación del sistema de Keily».
- **Un editor se traba o va muy lento:** cierra Chrome y otros programas, y edita un video a la vez. Es normal que en tu computadora tarde varias veces más que en una Mac.
- **Windows dice que la carpeta tiene acentos o «ñ»:** todo va en `C:\Keily` y `C:\editores-ia`, que no tienen acentos. No los muevas a Documentos.
- **Algo no quedó como querías:** díselo a Claude con tus palabras. Lo anota en las correcciones de esa marca para no repetirlo.
- **Cualquier otra cosa:** escríbele a Saúl por WhatsApp.
