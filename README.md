# Simulador de Noticias para Talleres de Alfabetización Mediática

> **Proyecto educativo** desarrollado para el programa de alfabetización mediática dirigido especialmente a personas adultas mayores.

---

## ¿Por qué existe este proyecto?

La desinformación afecta de manera desproporcionada a quienes tienen menos herramientas para identificar noticias falsas. Los adultos mayores, que se informan principalmente por WhatsApp y redes sociales, son un grupo especialmente vulnerable a cadenas de texto, titulares alarmistas y páginas que imitan portales de noticias reales.

Este simulador nació para **darles las herramientas**, no para señalarlos. El objetivo es que, después de un taller, cualquier participante pueda hacerse tres preguntas clave antes de reenviar una noticia:

1. ¿Quién dice esto y qué pruebas presenta?
2. ¿Lo confirman otros medios reconocidos?
3. ¿Los datos tienen fuente verificable?

---

## ¿Cómo funciona?

El proyecto consta de **dos páginas HTML independientes** que simulan el portal de noticias *Central Noticias | ¡Gente OPA!*. Cada página replica fielmente el diseño de un medio digital costarricense real (cabecera, categorías, barra de tipo de cambio, sidebar, footer) para que el ejercicio se sienta auténtico.

### 📄 Noticia del Taller — Simulación de Desinformación
**Archivo:** [`portal_gente_opa_simulaci_n_taller.html`](./portal_gente_opa_simulaci_n_taller.html)

Una **noticia falsa construida deliberadamente** con cinco señales de alerta («trampas») que el facilitador activa en clase:

| Trampa | Técnica de desinformación |
|--------|--------------------------|
| #1 | Error de competencias legales (la DIS no audita presupuestos universitarios) |
| #2 | Fuentes anónimas e inverificables («fuentes cercanas») |
| #3 | Mezcla de hechos reales con acusaciones falsas (el debate del FEES 2027 es real) |
| #4 | Falsa precisión matemática y códigos técnicos inventados |
| #5 | Falta de corroboración en otros medios |

**Modo Facilitador:** un botón discreto en el pie de página activa el análisis visual: resalta cada trampa con color amarillo, muestra insignias numeradas y tarjetas explicativas dentro del artículo.

---

### 📄 Prueba del Espejo — Sesgo de Confirmación
**Archivo:** [`portal_gente_opa_prueba_del_espejo.html`](./portal_gente_opa_prueba_del_espejo.html)

Una herramienta de dos pasos para explorar el **sesgo de confirmación**:

1. **Estado 1 (Máscara):** se muestra una noticia sobre irregularidades en contratos universitarios. El grupo vota si lo considera corrupción.
2. **Estado 2 (Realidad):** con un botón, el facilitador reemplaza toda la historia por el **caso real verificado** (contratos del Cuerpo de Bomberos con empresa brasileña ligada al PPSO). El grupo observa si cambia su reacción.
3. **Tabla Espejo:** comparación punto a punto entre ambas versiones para evidenciar que los hechos son estructuralmente idénticos.

---

## Estructura del proyecto

```
fake/
├── README.md                                      ← Este archivo
├── portal_gente_opa_simulaci_n_taller.html        ← Noticia falsa con 5 trampas
├── portal_gente_opa_prueba_del_espejo.html        ← Prueba del sesgo de confirmación
└── assets/
    ├── favicon.svg
    ├── thumb-taller.png                           ← Miniatura para redes (Taller)
    └── thumb-espejo.png                           ← Miniatura para redes (Espejo)
```

---

## Tecnologías utilizadas

- **HTML5** puro — sin frameworks de backend, sin instalación requerida
- **Tailwind CSS** (CDN) — para el diseño responsivo
- **Google Fonts** — Roboto, Inter y Merriweather
- **JavaScript vanilla** — para los modos facilitador, votación y cambio de artículo
- **SVG inline** — ilustraciones editoriales sin dependencias externas

> Los archivos funcionan directamente desde el sistema de archivos (`file://`) o publicados en GitHub Pages, sin necesidad de servidor.

---

## Uso en el aula

### Requisitos
- Un computador o tablet con navegador moderno
- Proyector o pantalla compartida
- Grupos de al menos 5 personas (ideal: 10-25)

### Flujo recomendado

**Taller de desinformación** (`simulaci_n_taller.html`):
1. Abrir la página en modo normal (el modo facilitador está oculto).
2. Pedir al grupo que lea la noticia y decida si la compartiría.
3. Activar el **Modo Facilitador** desde el pie de página.
4. Recorrer cada trampa numerada y discutir con el grupo.
5. Cerrar con la **Guía de las 5 Trampas** (botón en la barra amarilla).

**Prueba del espejo** (`prueba_del_espejo.html`):
1. Mostrar el **Estado 1** (versión universidad) y registrar los votos con los contadores del panel.
2. Pulsar **"Cambiar a la Noticia Real"** para revelar el caso real.
3. Comparar reacciones y abrir la **Tabla Espejo** para el análisis final.

---

## Créditos

Desarrollado por el equipo de producción de **¡Gente OPA! Canal 38** como recurso educativo de libre acceso para facilitadores, educadores y promotores comunitarios en Costa Rica.

*Todos los nombres de personas, empresas e instituciones usados en la noticia falsa son ficticios o se usan con fines estrictamente pedagógicos.*

---

*© 2026 Grupo Gente OPA Costa Rica — Uso educativo libre.*
