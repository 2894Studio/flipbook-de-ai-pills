{solo}

![Dibujo a lápiz de una cápsula desmontada en sus piezas, con anotaciones a mano.](assets/ilustraciones/ill-capsula.jpg){fit=page}

---

# Crear con IA {#indice}

## Mi guía práctica: conceptos, estrategia y herramientas

*por Sam London & 2894_*

En esta guía te comparto mis conocimientos y cómo yo utilizo varias herramientas para crear con IA. Nada de aquí es regla: es mi forma de trabajar hoy, contada tal cual.

**Qué encontrarás**

1. **[Vocabulario](#parte-1)**: [Markdown](#markdown) · [Prompt de sistema](#prompt-de-sistema) · [Skill](#skill) · [MCP](#mcp) · [Ventana de contexto](#ventana-de-contexto) · [Tokens](#tokens) · [API Key](#api-key) · [Repositorio](#repositorio) · [Pull Request](#pull-request) · [Despliegue](#despliegue)
2. **[Mi estrategia](#parte-2)**: de [brief](#paso-1) a [despliegue](#paso-8), en 8 pasos.
3. **[Caja de herramientas](#parte-3)**: [inspiración](#inspiracion), [componentes](#componentes), [herramientas de IA](#herramientas-ia), [publicar y conectar](#publicar) y [skills](#skills-herramientas).
4. **[Creaciones y cierre](#parte-4)**.

>> Versión 1. En tres meses seguramente ya no será igual.

---

## Parte 1 · Vocabulario {#parte-1}

Los conceptos que me tocó comprender para mejorar mis creaciones.

**Markdown (.md).** Un archivo de texto plano con formato simple; es el idioma favorito de la IA para leer tus instrucciones. Con unas pocas marcas (`#` para un título, `-` para una lista) le das estructura sin ruido. Aquí escribo mis briefs, planes y listas de ajustes, y hasta las [skills](#skill) son archivos .md. Figma también permite exportar tus diseños como .md. {#markdown}

![Diagrama a mano de la estructura de un prompt: rol, entorno, tono, objetivo, límites y secuencia.](assets/ilustraciones/ill-diagrama.jpg){fit=rest}

---

**Prompt de sistema.** El prompt que es fijo, el que indica cómo se comporta una herramienta o un agente. Lo escribe quien crea la herramienta, pero tú puedes sumar el tuyo con instrucciones fijas de proyecto (en Claude Code, un archivo `CLAUDE.md`) y así no repites lo mismo en cada mensaje. {#prompt-de-sistema}

**Skill.** Un "manual de buenas prácticas" que le inyectas a la IA para que adopte un criterio específico. Le da superpoderes en áreas varias: ¿hacer objetos en 3D, webs profesionales, saber de contabilidad? Para eso y más hay skills. Por dentro suelen ser un .md: ábrelo y léelo antes de instalarlo. Las que uso están en la [Caja de herramientas](#skills-herramientas). {#skill}

**MCP (Model Context Protocol).** El "enchufe universal" que permite a tu IA conectarse directamente con otras herramientas, como leer tus archivos de Figma o crear en Canva. Cada conexión da permisos, así que conecta solo lo que necesitas. {#mcp}

---

**Ventana de contexto (Context window).** Si la IA se carga de mucho contenido empezará a olvidar. Es su memoria de trabajo: conversación, archivos, instrucciones y skills, medida en [tokens](#tokens). Las herramientas tienen un indicador de qué tan cargada está: míralo y, si toca empezar un chat nuevo, deja lo importante escrito en un .md. {#ventana-de-contexto}

![Dibujo a mano de estructuras moleculares con las palabras Markdown, API y PR.](assets/ilustraciones/ill-vocab.jpg)

^ ↑ [Índice](#indice)

---

**Tokens.** La unidad mínima de texto y datos que procesa la IA. Es la divisa con la que se calculan tus créditos; cuantas más palabras o imágenes le mandes de golpe, más tokens gastas. Por eso mejor escribir en inglés, que suele necesitar menos tokens que el español, y no montar PDFs en Claude: pásale el contenido en [markdown](#markdown). {#tokens}

**API Key.** Tu llave privada y secreta. La contraseña que le demuestra a la IA quién eres para darte acceso y cobrarte los créditos a ti. Ten mucho cuidado con esto: no la pegues en cualquier sitio, ni en chats, ni en capturas, ni en un repositorio público. Si sospechas que se filtró, revócala y crea otra. {#api-key}

> ¡¡Esto no se comparte!!

---

**Repositorio (GitHub).** La nube donde vive tu proyecto con un historial de versiones infinito (como un Ctrl+Z a prueba de desastres) y te permitirá mirar proyectos de una herramienta a otra. Por ejemplo, de Claude Code a Antigravity. {#repositorio}

**Pull Request (PR).** Proponer cambios para revisión antes de fusionarlos al proyecto principal. Una buena práctica ya incorporada: en muchas herramientas verás un botón tipo "View Pull Request". Es el momento de revisar con calma lo que hizo la IA. {#pull-request}

**Despliegue.** Lo que hace la IA cuando le decimos: "Exporta y que esté disponible en mi URL". Servicios como [Vercel](https://vercel.com) y [Netlify](https://www.netlify.com) se conectan a tu repositorio y publican cada cambio que aceptas. {#despliegue}

^ ↑ [Índice](#indice)

---

## Parte 2 · Mi estrategia {#parte-2}

Así suelo hacer mis prompts para iniciar un nuevo proyecto, sobre todo si es grande, como una web o una herramienta. Yo uso Claude Code al inicio de mi proceso.

1. **Brief.** Empiezo por un brief, en [markdown](#markdown). Ahí pongo todo lo que investigué (referencias visuales y comerciales, moodboards, colores, tipografías) y empiezo a darle orden a las ideas antes de enviárselas a Claude. Si es una herramienta, exploro cómo me gustaría que funcionase y los pasos para llegar a la meta. Las [referencias](#inspiracion) salen de la Caja de herramientas. {#paso-1}
2. **Entorno y repositorio.** Creo el entorno y mi [repositorio](#repositorio) en GitHub, y conecto GitHub con la herramienta que voy a usar. {#paso-2}
3. **Modo plan.** Le doy el brief a la IA y, en modo plan, le pregunto cómo lo haría, qué necesitará y cómo se puede mejorar. Aquí incluyo las [skills](#skill), markdowns, conectores ([MCP](#mcp)) y [APIs](#api-key) que me ayuden a tener un mejor resultado. En este punto uso un **modelo de gran capacidad**. {#paso-3}

---

4. **Elegir y ejecutar.** Con un plan que me guste y las formas de generarlo a la vista, escojo una y la ejecuto. Ya tengo mi primera versión. {#paso-4}
5. **Ajustes e interacciones.** Creo un documento con todos los ajustes que veo. Si me gusta el resultado y logra el objetivo, empiezo a incluir interacciones cool (hay ideas en [Componentes](#componentes)). Aquí uso un **modelo menos potente**. {#paso-5}
6. **Contenido y ramas.** Cargo contenido y ajusto textos. Si hago cambios grandes, no trabajo sobre la versión original que me gusta: imagino ramas que luego se suman al proyecto o se descartan, y reviso con un [Pull Request](#pull-request). {#paso-6}

---

7. **Revisión.** Reviso con skills que sea usable, accesible y responsive (por ejemplo, [Accessibility Compliance](#accessibility-compliance)). Y no dejo de echarle un buen vistazo humano. {#paso-7}
8. **Despliegue.** Lo subo con herramientas para [desplegar](#despliegue) de manera gratuita, como Vercel y Netlify. {#paso-8}

![Diagrama a mano de ramas de un proyecto: main, dev, feature, bugfix, release y hotfix con sus fusiones.](assets/ilustraciones/ill-ramas.jpg)

^ ↑ [Índice](#indice)

---

## Parte 3 · Caja de herramientas {#parte-3}

### Inspiración y referencias {#inspiracion}

- **[Godly](https://godly.design/)**: galería curada de inspiración en diseño web, apps y UI.
- **[Footer.design](https://footer.design)**: galería de pies de página, filtrable por tipo y estilo.
- **[CTA Gallery](https://cta.gallery)**: llamadas a la acción de sitios reales.
- **[Refero Styles](https://styles.refero.design)**: estilos de diseño documentados en .md, listos para darle a una IA.
- **[Mobbin](https://mobbin.com)**: pantallas y flujos reales de apps.
- **[21st.dev](https://21st.dev)**: componentes de interfaz listos para instalar y adaptar.

### Componentes, markdowns e interacciones {#componentes}

- **[React Bits](https://reactbits.dev)**: más de cien componentes animados en React (texto, fondos, interfaz).
- **[Originkit](https://originkit.dev)**: componentes animados para Framer, React y para tu IA mediante [MCP](#mcp).
- **[Design Systems One](https://designsystems.one)**: referencia de design systems, con herramientas gratuitas y recursos para generar un `design.md`.

---

### Herramientas de IA {#herramientas-ia}

- **[Claude](https://claude.ai)**: el asistente de IA de Anthropic. Con Claude Code trabajo sobre mi [repositorio](#repositorio); es donde empiezo mi proceso.
- **[Visual Studio Code](https://code.visualstudio.com)**: el editor de código gratuito de Microsoft. Admite extensiones y asistentes de IA.
- **[Antigravity](https://antigravity.google)**: el editor con agentes de IA de Google. Puedes abrir en él el mismo repositorio que en otra herramienta.
- **[Google AI Studio](https://aistudio.google.com)**: el espacio de Google para probar sus modelos Gemini y crear prototipos desde el navegador.
- **[Google Flow](https://flow.google)**: el estudio creativo de Google para generar video e imágenes con IA a partir de texto.
- **[Flora AI](https://www.flora.ai)**: lienzo visual para crear imágenes, video, audio, texto y 3D con IA, todo conectado en un mismo espacio.
- **[ElevenLabs](https://elevenlabs.io)**: plataforma de voz con IA: genera voces y audio a partir de texto.

^ [↑ Índice](#indice)

---

### Publicar y conectar {#publicar}

- **[GitHub](https://github.com)**: la nube donde vive tu [repositorio](#repositorio), con el historial de versiones. Vercel y Netlify se conectan a él para publicar.
- **[Vercel](https://vercel.com)**: publica tu proyecto desde el repositorio y se actualiza con cada cambio que aceptas. Tiene plan gratuito.
- **[Netlify](https://www.netlify.com)**: alternativa a Vercel para publicar sitios desde el repositorio, también con plan gratuito.
- **[Supabase](https://supabase.com)**: base de datos (Postgres), usuarios y archivos para tus proyectos, sin montar un servidor.

^ [↑ Índice](#indice)

---

### Skills {#skills-herramientas}

- **[Impeccable](https://impeccable.style)**: le da a la IA un vocabulario de diseño, con comandos como `/impeccable audit` y `/impeccable polish`. Nació a partir de [Frontend design](#frontend-design). {#impeccable}
- **[Taste](https://tasteskill.dev)**: evita las páginas genéricas con referencias de diseño y reglas de composición, y revisa el sitio terminado en escritorio y móvil. {#taste}
- **Deep research**: investigación a fondo, con varias búsquedas y un informe final. La uso para el [brief](#paso-1). {#deep-research}
- **[Frontend design](https://github.com/anthropics/skills/tree/main/skills/frontend-design)**: la skill de diseño frontend de Anthropic, para interfaces con intención y no genéricas. {#frontend-design}
- **[Accessibility Compliance](https://github.com/wshobson/agents)**: accesibilidad según WCAG 2.2, con patrones ARIA y lectores de pantalla. Va en la [revisión](#paso-7). {#accessibility-compliance}

^ ↑ [Índice](#indice)

---

## Parte 4 · Creaciones y cierre {#parte-4}

### Creaciones de 2894_

- **[2894.studio](https://www.2894.studio/)**: página de nuestro estudio de IA y diseño.
- **[Laboratorio de creatividad](https://breaktheblock.org)** (Break the Block): un recorrido interactivo de técnicas para generar ideas, basado en las cuatro fases del pensamiento creativo de Graham Wallas. Tiras un dado, repasas los fundamentos y recibes retos prácticos.
- **[2894 Playground](https://2894playground.click)**: sitio de micro interacciones chulas.

> Todo esto lo creamos con un proceso similar al que planteé anteriormente.

---

## Una última cosa

Espero que te sea de mucha ayuda. Te recuerdo que nada de esto es regla: cada quien crea su proceso y lo adapta. Yo aprendo cosas todos los días y estoy seguro de que en tres meses mi proceso será distinto.

Esto es solo una guía.

^ ↑ [Volver al índice](#indice)

---

{solo}

![Dibujo a lápiz de un rostro con los ojos cerrados y líneas guía de proporción.](assets/ilustraciones/ill-rostro.jpg){fit=center}
