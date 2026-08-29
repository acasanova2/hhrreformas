# INSTRUCCIONES GENERALES DEL PROYECTO — HHR Reformas (Landing Page)

Estas instrucciones son PERMANENTES y deben aplicarse en TODO lo que se genere
o modifique en este proyecto, aunque no se repitan en cada prompt. Si una
petición futura entra en conflicto con esto, se debe avisar antes de romper
la coherencia visual.

## 1. Identidad de marca
- Empresa: HHR Reformas — servicio premium de reformas de hogar en Barcelona.
- Personalidad: fiable, experta y sofisticada, con calidez mediterránea.
- Estilo: "Modern Minimalism with Tactile Warmth" — minimalismo con textura
  cálida. Mucho espacio en blanco para que respiren las fotos de reformas,
  geometría suave, contraste alto en los elementos clave, nada "clínico" ni frío.

## 2. Paleta de colores (usar SIEMPRE estos valores exactos, no inventar otros)
| Token | Valor | Uso |
|---|---|---|
| Primary (Terracota) | `#9a4026` | CTAs principales y momentos de marca |
| On-primary | `#ffffff` | Texto sobre primary |
| Primary container | `#ba573c` | Variante de primary |
| Secondary (Azul marino) | `#4f6073` | Cabeceras, navegación, estructura/autoridad |
| On-secondary | `#ffffff` | Texto sobre secondary |
| Secondary container | `#d2e4fb` | Fondos suaves relacionados con secondary |
| Tertiary (Madera/Arena) | `#615c47` | Fondos alternos, calculadora de presupuesto |
| Tertiary container | `#7b745e` | Variante de tertiary |
| Background / Surface | `#fbf9f8` | Fondo base |
| Surface container low | `#f5f3f3` | Fondo de secciones alternas |
| Surface container | `#efeded` | Fondo de tarjetas/bloques |
| On-surface (texto) | `#1b1c1c` | Texto principal |
| On-surface variant | `#56423d` | Texto secundario |
| Outline | `#89726c` | Bordes |
| Outline variant | `#dcc0b9` | Bordes suaves |
| Error | `#ba1a1a` | Estados de error |

Uso: Terracota = CTAs principales y momentos de marca. Azul marino = cabeceras,
navegación y elementos de estructura/autoridad. Arena/Madera = fondos alternos
para romper el blanco puro. Gris/slate = texto de cuerpo y bordes sutiles.

## 3. Tipografía
- Titulares: **Montserrat** (700 en display, 600 en headline). Interletrado
  ligeramente negativo (-0.01/-0.02em) en tamaños grandes para look editorial.
- Cuerpo/UI: **Inter** (400 en texto de cuerpo, 600 en labels).

| Estilo | Fuente | Tamaño | Peso | Interlineado | Extra |
|---|---|---|---|---|---|
| display-lg | Montserrat | 48px | 700 | 56px | letter-spacing -0.02em |
| display-lg-mobile | Montserrat | 32px | 700 | 40px | letter-spacing -0.01em |
| headline-md | Montserrat | 32px | 600 | 40px | — |
| headline-sm | Montserrat | 24px | 600 | 32px | — |
| body-lg | Inter | 18px | 400 | 28px | — |
| body-md | Inter | 16px | 400 | 24px | — |
| label-md | Inter | 14px | 600 | 20px | letter-spacing 0.05em, uppercase en botones/labels |

## 4. Layout y espaciado
- Base de espaciado: grid de 8px.
- Desktop: grid de 12 columnas, max-width 1280px, gutter 24px.
- Mobile: grid de 4 columnas, márgenes laterales 16px.
- Separación entre secciones: 80–120px (generosa, para diferenciar cada
  servicio/etapa de la reforma).
- Las fotografías pueden romper el grid o ir a ancho completo para dar
  sensación inmersiva.

## 5. Formas y elevación
- Radio de borde estándar (botones, inputs, cards pequeñas): `0.5rem`.
- Radio grande (bloques de contenido, cards de proyectos destacados):
  `1.5rem` (rounded-xl).
- Nada de sombras duras. Solo una sombra "ambient" muy suave:
  `0px 4px 20px rgba(26, 43, 60, 0.08)` (tintada con el navy, no negro puro).
- En hover: elevar ligeramente con sombra algo más marcada pero siempre difusa.
- Iconos: trazo medio (2px), terminales ligeramente redondeados.

## 6. Componentes — reglas fijas
- **Botón primario**: fondo terracota, texto blanco, todo en mayúsculas, bold.
- **Botón secundario**: borde navy 2px, texto navy, fondo transparente.
- **Botón terciario/ghost**: solo texto, subrayado al hover (para "Leer más").
- **Cards de proyecto**: imagen de cabecera 16:9, padding interno 24px,
  título en headline-sm.
- **Inputs**: borde gris claro `#E0E0E0`; al hacer focus, borde pasa a navy.
  Labels siempre visibles encima del campo (label-md).
- **Slider Antes/Después**: control con tirador en color terracota.
- **Línea de proceso ("Reforma")**: línea vertical en navy con nodos en terracota.
- **Calculadora de presupuesto**: caja destacada con fondo tertiary/arena.

## 7. Estructura de la página (mantener este orden y estos IDs de sección)
1. `#inicio` — Hero a pantalla casi completa (min-h 90vh) + barra de confianza.
2. `#reformas` — Sección de servicios generales (grid de servicios).
3. `#cocinas` — Reformas de cocinas.
4. `#banos` — Reformas de baños.
5. `#pintura` — Servicio de pintura.
6. `#proyectos` — Galería de proyectos/casos (cards con imagen 16:9).
7. `#resenas` — Reseñas/testimonios de clientes.
8. `#contacto` — Formulario de contacto / petición de presupuesto.

Todas las secciones nuevas deben integrarse en este esquema de IDs y no romper
el orden narrativo (confianza → servicios → prueba social → conversión).

## 8. Tono de contenido
- Textos en español, cercanos pero profesionales. Evitar tecnicismos innecesarios.
- Los CTAs deben orientarse siempre a pedir presupuesto/contacto ("Solicita tu
  presupuesto gratis", "Habla con un experto", etc.).
- Priorizar mensajes de confianza (años de experiencia, garantía, proyectos
  entregados) cerca del hero y antes del formulario final.

## 9. Responsive y accesibilidad
- Mobile-first en el comportamiento, pero el diseño desktop es un grid fijo
  de 12 columnas — no tratarlo como "desktop-first estirado a mobile".
- Contraste de texto siempre AA como mínimo (usar on-surface/on-primary tal
  y como están definidos, no grises inventados).
- Los inputs de formulario deben tener label visible siempre, no solo placeholder.

## 10. Qué NO hacer
- No introducir colores, fuentes, radios de borde o sombras fuera de los
  definidos arriba.
- No usar sombras negras duras ni bordes muy marcados (rompe el estilo "Ambient").
- No cambiar Montserrat/Inter por otras fuentes.
- No eliminar ni reordenar las secciones existentes sin pedir confirmación.

---

Cuando se genere código nuevo (HTML/CSS/Tailwind/React, etc.), estas variables
de diseño deben reutilizarse de forma consistente en todo el proyecto, tal y
como se definieron en el archivo `DESIGN.md` original del proyecto. Si el
proyecto usa Tailwind, se recomienda registrar estos valores como tokens en
la configuración (`tailwind.config`) en lugar de usar valores hex sueltos en
el código.
