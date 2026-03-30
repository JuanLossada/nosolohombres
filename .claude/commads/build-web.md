# 🧠 PROMPT MAESTRO — WEB NOSOLOHOMBRES
## Instrucciones completas para construir el sitio web desde cero

---

> **Cómo usar este prompt:**
> Copia todo el bloque dentro de las líneas `---PROMPT INICIO---` y `---PROMPT FIN---`
> y pégalo directamente en Claude, ChatGPT-4o, o cualquier LLM con capacidad de generar código.
> El prompt está diseñado para generar un archivo HTML único, completo y listo para publicar.

---

---PROMPT INICIO---

Actúa como un desarrollador frontend senior y diseñador UX/UI experto en sitios web médicos de alta conversión. Tu objetivo es construir el sitio web completo de **nosolohombres**, un centro de especialidades genitourinarias ubicado en Maracaibo, Venezuela.

---

## 🏥 CONTEXTO DEL NEGOCIO

**Nombre del centro:** nosolohombres  
**Tagline:** *"Tu salud urológica, en manos expertas"*  
**Especialidad:** Centro de especialidades genitourinarias — urología, cirugía mínimamente invasiva y urodinámica  
**Ubicación:** Maracaibo, Venezuela  
**Canal de contacto principal:** WhatsApp (número a rellenar: `+58 XXX XXX XXXX`)  
**Instagram:** @nosolohombres  
**Público objetivo:**
- Hombres de 35–70 años con patologías prostáticas, litiasis, disfunción sexual
- Mujeres con incontinencia urinaria, infecciones recurrentes, estudio urodinámico
- Pacientes con seguro médico privado (HCM) en Venezuela

**Tono de marca:** Moderno, claro, confiable, sin tecnicismos innecesarios. Rompe el tabú de hablar de salud urológica.

---

## 🎨 DIRECCIÓN ESTÉTICA Y DISEÑO

**Estilo visual:** Clínico-moderno con carácter. Limpio pero con personalidad.  
**Paleta de colores:**
```
--color-primary: #0A2540;       /* Azul marino profundo — confianza médica */
--color-accent: #00C9A7;        /* Verde-turquesa — salud, vida, modernidad */
--color-accent-warm: #FF6B35;   /* Naranja suave — llamadas a la acción */
--color-bg: #F7F9FC;            /* Fondo gris muy claro */
--color-bg-dark: #0A2540;       /* Fondo oscuro para secciones hero */
--color-text: #1A1A2E;          /* Texto principal */
--color-text-light: #6B7280;    /* Texto secundario */
--color-white: #FFFFFF;
```

**Tipografía:**
- Display / Headings: `'Playfair Display'` (Google Fonts) — elegante, autoridad médica
- Body / UI: `'DM Sans'` (Google Fonts) — legible, moderno, accesible

**Efectos visuales:**
- Fondo del hero con gradiente diagonal de `--color-bg-dark` a `#1a3a5c`
- Tarjetas de servicios con sombra suave y borde izquierdo de `--color-accent`
- Botón CTA principal en `--color-accent-warm` con hover en escala y sombra
- Animaciones de entrada sutiles con `opacity` y `translateY` al hacer scroll (Intersection Observer)
- Ícono flotante de WhatsApp fijo en la esquina inferior derecha, con pulso animado

---

## 📄 ESTRUCTURA DE PÁGINAS (todo en un solo archivo HTML)

Construye un **Single Page Application (SPA)** con navegación por anclas suaves. Las secciones son:

### SECCIÓN 1 — HERO
- Fondo oscuro con gradiente azul marino
- Logo o nombre "nosolohombres" en tipografía grande
- Tagline: *"Urología especializada. Sin tabúes. Sin esperas innecesarias."*
- Subtítulo: *"Centro de especialidades genitourinarias en Maracaibo, Venezuela"*
- Dos botones CTA:
  - Principal: `📲 Agendar cita por WhatsApp` → link directo a WhatsApp
  - Secundario: `Ver servicios` → ancla a sección servicios
- Imagen de fondo sutil: gradiente con formas geométricas suaves (CSS puro, sin imágenes externas)
- Badge de confianza: *"✓ Cirugía mínimamente invasiva · ✓ Urodinámica · ✓ Atención con seguros"*

### SECCIÓN 2 — POR QUÉ NOSOLOHOMBRES
- Headline: *"Porque la salud urológica no tiene género"*
- 3 columnas con íconos SVG inline:
  1. 🔬 **Especialización total** — Solo urología. Todo nuestro equipo, equipamiento y experiencia enfocados en una sola área.
  2. 🏥 **Cirugía mínimamente invasiva** — Procedimientos modernos con menor recuperación y menor riesgo.
  3. 💬 **Sin tabúes** — Hablamos de salud sexual, prostática y urinaria con normalidad y respeto.

### SECCIÓN 3 — SERVICIOS
- Headline: *"¿En qué podemos ayudarte?"*
- Grid de 6 tarjetas de servicio con ícono SVG, nombre y descripción breve:

  1. **Consulta urológica** — Evaluación especializada de patologías del tracto urinario masculino y femenino. Diagnóstico preciso y plan de tratamiento personalizado.
  2. **Cirugía mínimamente invasiva** — Endourología, laparoscopia y procedimientos endoscópicos. Menor dolor, menos días de recuperación, mismos resultados.
  3. **Urodinámica** — Estudio funcional del tracto urinario inferior. Diagnóstico de incontinencia, vejigas hiperactivas y obstrucciones. Uno de los pocos centros con este estudio en el occidente venezolano.
  4. **Salud prostática** — Evaluación del PSA, ecosonografía prostática, biopsia. Detección temprana de hiperplasia y cáncer de próstata.
  5. **Disfunción sexual masculina** — Tratamiento médico-quirúrgico de disfunción eréctil, eyaculación precoz y otras patologías andrológicas.
  6. **Teleconsulta** — Primera valoración o seguimiento postoperatorio desde cualquier lugar del estado Zulia o Venezuela, por videollamada.

### SECCIÓN 4 — SEGUROS ACEPTADOS
- Headline: *"Trabajamos con tu seguro médico"*
- Subtítulo: *"Atendemos pacientes con HCM de las principales aseguradoras de Venezuela"*
- Grid de logos de texto estilizados (sin imágenes externas):
  Mercantil Seguros · Mapfre · Seguros Caracas · Oceánica · La Internacional · Seguros Universitas
- Nota al pie: *"¿No ves tu seguro? Consúltanos. Estamos en proceso de ampliación de convenios."*
- CTA: `Verificar mi cobertura` → WhatsApp

### SECCIÓN 5 — TESTIMONIO / CONFIANZA
- Fondo en `--color-accent` suave
- Número estadístico grande: `+500` pacientes atendidos (o el dato real que corresponda)
- Cita de testimonio ficticia de ejemplo (en cursiva, indicando que es representativa):
  *"Por fin un especialista que explica todo con claridad y no me hace esperar semanas. El estudio urodinámico resolvió algo que tenía años sin diagnóstico."* — Paciente, Maracaibo
- 3 badges: ✓ Equipo certificado · ✓ Equipamiento de última generación · ✓ Atención personalizada

### SECCIÓN 6 — CÓMO AGENDAR
- Headline: *"Agendar es fácil. Tu salud no puede esperar."*
- 3 pasos visuales con numeración grande:
  1. Escríbenos por WhatsApp con tu nombre y motivo de consulta
  2. Te confirmamos fecha y hora en menos de 2 horas
  3. Ven a tu cita o conéctate desde casa si eliges teleconsulta
- Botón CTA grande: `📲 Escribir por WhatsApp ahora`
- Horario de atención: Lunes a Viernes 8:00am – 5:00pm · Sábados 9:00am – 12:00m

### SECCIÓN 7 — CONTACTO Y UBICACIÓN
- Formulario de contacto simple: Nombre, teléfono, motivo de consulta, botón de envío
  *(El formulario no requiere backend: al enviar, abre WhatsApp con los datos prellenados usando `wa.me` con texto codificado en URL)*
- Datos de contacto:
  - 📱 WhatsApp: `+58 XXX XXX XXXX`
  - 📸 Instagram: @nosolohombres
  - 📍 Dirección: [DIRECCIÓN A COMPLETAR], Maracaibo, Venezuela
- Mapa de Google embebido (con iframe placeholder comentado para que el cliente lo active)

### SECCIÓN 8 — FOOTER
- Logo/nombre del centro
- Links rápidos a cada sección
- Texto legal: *"© 2025 nosolohombres · Centro de Especialidades Genitourinarias · Maracaibo, Venezuela"*
- Ícono de WhatsApp e Instagram con links

---

## ⚙️ REQUISITOS TÉCNICOS

### Stack
- **Un solo archivo:** `index.html` completo (HTML + CSS en `<style>` + JS en `<script>`)
- **Sin dependencias externas** excepto:
  - Google Fonts (link en `<head>`)
  - Íconos: usar SVG inline (no FontAwesome, no librerías externas)
- **Compatible con hosting estático:** Netlify, GitHub Pages, Hostinger, cualquier servidor básico
- **Sin frameworks:** HTML, CSS y vanilla JavaScript puros

### Performance y accesibilidad
- Imágenes: ninguna imagen externa; todo el contenido visual con CSS (gradientes, formas, SVG inline)
- `<meta>` SEO completos: title, description, og:tags para redes sociales
- Title sugerido: `nosolohombres | Urología Especializada en Maracaibo, Venezuela`
- Description: `Centro de especialidades genitourinarias en Maracaibo. Cirugía mínimamente invasiva, urodinámica y consulta urológica. Atendemos con seguros médicos. Agenda tu cita por WhatsApp.`
- Mobile-first: diseño 100% responsive con breakpoints en 768px y 1024px
- Scroll suave: `scroll-behavior: smooth` en `html`
- Navegación sticky con cambio de estilo al hacer scroll (transparente → sólido)

### Interactividad JavaScript
- Menú hamburguesa en mobile
- Animaciones de entrada con `IntersectionObserver` (fade-in + slide-up al aparecer en viewport)
- Botón de WhatsApp flotante con animación de pulso CSS
- Formulario de contacto que construye un mensaje de WhatsApp y abre `wa.me` al enviar
- Smooth scroll al hacer click en los links del menú

### WhatsApp Integration
Todos los CTAs de WhatsApp deben usar este formato:
```
https://wa.me/58XXXXXXXXXX?text=Hola%2C%20me%20interesa%20agendar%20una%20cita%20en%20nosolohombres.%20Mi%20nombre%20es%20...
```
Reemplazar `58XXXXXXXXXX` con el número real del centro.

---

## 📝 TEXTOS FINALES A USAR EN EL CÓDIGO

### Menú de navegación
`Inicio · Servicios · Seguros · ¿Cómo agendar? · Contacto · 📲 Agendar cita`

### Microcopy de botones
- CTA principal: `📲 Agendar cita por WhatsApp`
- CTA secundario: `Ver servicios`
- CTA seguros: `Verificar mi cobertura`
- CTA contacto: `Escribir por WhatsApp ahora`
- Botón flotante: `WhatsApp`

### Mensaje automático de WhatsApp (precompletado)
```
Hola, me interesa agendar una cita en nosolohombres.
Mi nombre es [nombre].
Motivo de consulta: [motivo].
```

---

## ✅ ENTREGABLE ESPERADO

Un archivo `index.html` único que:
1. Se abra directamente en cualquier navegador sin servidor
2. Sea 100% responsive en móvil, tablet y desktop
3. Tenga todos los textos ya escritos en español
4. Tenga los colores y tipografías definidos implementados
5. Funcione el botón flotante de WhatsApp con el número placeholder `+58 XXX XXX XXXX`
6. Tenga comentarios HTML claros `<!-- EDITAR: descripción -->` en todos los campos que el cliente debe personalizar (número de WhatsApp, dirección, fotos, etc.)
7. Sea fácilmente publicable en Netlify arrastrando el archivo (drag & drop)

---

## 🔖 CAMPOS QUE EL CLIENTE DEBE PERSONALIZAR (marcar con comentario en el código)

```html
<!-- EDITAR: Número de WhatsApp (formato internacional sin +) -->
<!-- EDITAR: Dirección física del consultorio -->
<!-- EDITAR: Horario de atención -->
<!-- EDITAR: Nombre del médico o equipo -->
<!-- EDITAR: Número de pacientes atendidos -->
<!-- EDITAR: Enlace al mapa de Google (iframe) -->
<!-- EDITAR: Foto del consultorio (reemplazar fondo CSS por imagen real) -->
<!-- EDITAR: Seguros médicos confirmados como activos -->
```

---PROMPT FIN---

---

## 📌 INSTRUCCIONES POST-GENERACIÓN

Una vez que el LLM genere el archivo `index.html`, sigue estos pasos:

### Para publicar en Netlify (gratis, 2 minutos):
1. Ir a [netlify.com](https://netlify.com) y crear cuenta gratuita
2. En el dashboard, arrastrar el archivo `index.html` al área de deploy
3. Netlify genera automáticamente una URL como `nosolohombres.netlify.app`
4. Para conectar tu dominio propio: en Netlify → Domain Settings → Add custom domain

### Para publicar en GitHub Pages (gratis):
1. Crear repositorio público en GitHub
2. Subir `index.html`
3. En Settings → Pages → Source: main branch
4. URL: `tuusuario.github.io/nosolohombres`

### Para conectar el dominio de Namecheap:
1. En Namecheap → Manage Domain → Advanced DNS
2. Agregar registro `A` apuntando a la IP de Netlify
3. Agregar `CNAME` www apuntando a tu URL de Netlify
4. Esperar 24–48h para propagación DNS

---

## 🧩 PROMPTS COMPLEMENTARIOS (ejecutar después del sitio base)

### Para generar el contenido del blog/SEO:
```
Actúa como un redactor médico SEO especializado en urología hispanohablante.
Escribe 5 artículos de blog optimizados para SEO local sobre los siguientes temas,
enfocados en pacientes de Maracaibo, Venezuela:
1. "¿Cuándo ir al urólogo? 7 señales que no debes ignorar"
2. "¿Qué es la urodinámica y para qué sirve?"
3. "Cirugía de próstata mínimamente invasiva: qué esperar"
4. "Incontinencia urinaria en mujeres: causas y tratamiento"
5. "Cáncer de próstata: detección temprana en Venezuela"
Cada artículo debe tener: título H1, meta description, 600–800 palabras,
subtítulos H2, CTA final hacia WhatsApp de nosolohombres.
```

### Para generar el calendario de Instagram:
```
Crea un calendario de contenido para Instagram de 30 días para @nosolohombres,
centro urológico en Maracaibo, Venezuela. Incluye: tipo de post (Reel/Carrusel/Imagen),
tema, caption completo con emojis y hashtags, y el mejor horario de publicación.
Tono: educativo, sin tabúes, accesible para pacientes no médicos.
```

### Para generar los mensajes automáticos de WhatsApp Business:
```
Crea los 5 mensajes automáticos de WhatsApp Business para nosolohombres,
centro urológico en Maracaibo: (1) Bienvenida, (2) Ausencia fuera de horario,
(3) Confirmación de cita, (4) Recordatorio 24h antes de la cita,
(5) Seguimiento postoperatorio. Tono: cálido, profesional, claro.
```

---

*Documento generado como parte del Plan de Presencia Digital de nosolohombres*
*Versión 1.0 — Maracaibo, Venezuela — 2025*
