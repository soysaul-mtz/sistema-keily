# 3 · Edición: qué editor va con qué video

Para Claude: los editores de Keily están todos en **una sola carpeta**, `C:\editores-ia`, con una sola instalación. Dentro hay cinco motores y **un editor por marca**. Esta guía dice cuál usar; las reglas de cómo edita cada motor están en su propia guía: léela completa antes de editar. Ninguno usa Ubuntu ni WSL.

## Un editor por marca

| Marca | Su editor | Cómo se pide |
|---|---|---|
| KeilyLatinaCEO | `C:\editores-ia\marcas\keilylatinaceo` | «Edita este video para KeilyLatinaCEO» |
| Freeway Insurance | `C:\editores-ia\marcas\freeway-insurance` | «Hazme un video animado de Freeway sobre…» |
| Innovative Co. | `C:\editores-ia\marcas\innovative-co` | «Edita estas tomas para Innovative» |

Cada carpeta trae `ESTILO.md` (qué motor hace cada pieza, cómo se ve y sus reglas fijas), `CORRECCIONES.md` y sus datos. **Antes de cualquier pieza:** `PY marca.py usar <marca>` y lee esos dos archivos. Está explicado en `C:\editores-ia\CLAUDE.md`.

Si el editor de una marca todavía no existe o su estilo dice «SIN APROBAR», primero se crea con su archivo de `C:\Keily\sistema\editores\` (`EDITOR-<MARCA>.md`).

## Cuál motor usar

| El video es… | Motor | Carpeta en `C:\editores-ia` |
|---|---|---|
| Ella hablando a cámara, del diario | **Cinematic Cut** | `cinematic-cut` |
| Ella a cámara, un video importante (su historia, un lanzamiento) con animaciones | **Cinematic 3D** | `cinematic-3d` |
| Un testimonio o una entrevista (un cliente, una plática) | **Testimoniales** | `testimoniales` |
| Un tema explicado sin que nadie salga a cámara (blanco y negro, con voz) | **Videos animados** | `videos-animados` |
| Tomas de producto de Innovative (sin hablar) | **Cinematic Cut**, sin subtítulos | `cinematic-cut` |

Si no queda claro cuál va, **usa Cinematic Cut**: es el más ligero y el que mejor corre en su computadora. Si pide «el de las animaciones» o «el 3D», es Cinematic 3D. Si pide «el de blanco y negro» o «sin salir yo», es el de videos animados.

## Su computadora manda

Windows 11, procesador i3 y 8 GB de memoria. Eso cambia cómo se trabaja:

- **Un video a la vez.** Nunca dos editores abiertos.
- Antes de editar, pídele cerrar Chrome y lo que no use.
- **Cinematic Cut** es el del diario porque solo corta y pone subtítulos: es el más rápido.
- **Cinematic 3D** y los **videos animados** dibujan cada cuadro con el navegador: en su computadora pueden tardar bastante. Avísale antes («este tarda; puedes dejarlo trabajando») y usa pocas animaciones 3D pesadas.
- Siempre en 1080 × 1920. Nunca 4K.
- Si un editor ofrece el modelo de voz completo (1.6 GB), se queda con el ligero salvo que el texto salga con muchos errores.

Si al medir resulta que un editor no es práctico en su computadora, dilo tal cual, con el tiempo que tardó. No lo disfraces.

## Sus datos para cada marca

Viven en el editor de cada marca: `C:\editores-ia\marcas\<marca>\kit.json` (videos a cámara) y `animados.json` (videos animados). Los motores leen solos los de la marca activa: no se copia nada a mano.

- Dile en una línea para qué marca estás editando, para que lo confirme.
- Si un motor pide un dato que no viene ahí, tómalo de la hoja de la marca. Solo pregunta si de verdad no está.
- `cta` va vacío a propósito: todavía no hay ninguna palabra clave funcionando (`guias/6-PALABRAS-CLAVE.md`).
- El color de acento no viene puesto: se saca de los archivos oficiales de su carpeta de marca la primera vez y se guarda en su `kit.json` como `"acento"`.
- `piel` es el retoque aprobado, muy sutil. No se sube.

## De dónde salen los videos y a dónde van

- Crudos: `C:\Keily\<marca>\1 Crudos\`
- Terminados: `C:\Keily\<marca>\2 Editados\`, con un nombre que se entienda: `2026-12-21 de-empleada-a-duena.mp4`

Graba con iPhone. Sus videos traen **retomas y plática entre tomas**, y a veces llegan en **varios clips**: si son varios clips del mismo video, júntalos en orden antes de pedir el plan y dile en qué orden los pusiste.

Los videos de iPhone suelen venir en HDR. Los editores lo convierten solos al cortar: pásales siempre el original, no una copia de WhatsApp.

## Cómo quiere que se vea

| Marca | Edición |
|---|---|
| **KeilyLatinaCEO** | Natural y elegante. Subtítulos limpios con la palabra importante resaltada. En Cinematic 3D, aspecto **Editorial** o **Cálido** |
| **Freeway Insurance** | Profesional y clara, con gráficos que ayuden a entender. Colores oficiales de la franquicia |
| **Innovative Co.** | Premium, con el producto como protagonista. Poco texto. Crema y lila con acento lima |

Para las tres:

- **Retoque natural.** Filtro de cara muy suave. Nada que le cambie las facciones ni el aspecto real de un producto.
- **Texto nunca encima de su cara** ni fuera de la zona segura de Instagram.
- **Su fondo real se queda.** No se recorta su silueta ni se le pone nada detrás.
- **Música:** todavía no tiene música con licencia. Mientras no tenga, los videos salen con su voz y efectos de sonido. No uses canciones comerciales.
- **Lo que se tapa siempre:** datos de clientes, pólizas, licencias, direcciones, saldos, cuentas, correos privados y documentos internos.

## El flujo, igual en todos

1. Confirma la marca y déjala activa: `PY marca.py usar <marca>`.
2. El editor transcribe y propone un **plan**. Enséñaselo en el chat, corto.
3. **No se edita nada hasta que diga «sí».**
4. Edita, revisa con las revisiones del propio editor y deja el video en `2 Editados`.
5. Enséñaselo. Correcciones: como máximo dos rondas, y solo lo que pidió.
6. Lo aprobado pasa a publicación (`guias/5-PUBLICACION.md`).

## Videos largos y clips

También le interesan videos largos (YouTube, clases) y sacar clips de grabaciones. **Hoy no produce ese material**, así que no se instala nada para eso. Cuando tenga su primera grabación larga, que le avise a Saúl.
