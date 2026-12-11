# Adelanto para venta de autos — definición y operación del piloto

Última actualización: 2026-08-31  
Estado: Piloto implementado, pendiente de lanzamiento outbound  
Marca: SWIP  
Cobertura inicial: CDMX y Estado de México

## Resumen ejecutivo

SWIP ofrece un adelanto a propietarios que ya están vendiendo su automóvil y
necesitan liquidez antes de encontrar al comprador final. Después de revisar la
unidad, su documentación, condición y valor libro, SWIP puede presentar una
propuesta formal. Si el propietario acepta y se formaliza la operación, recibe
el adelanto y SWIP lo acompaña en la comercialización.

La regla central e invariable del producto es:

> SWIP nunca compra el vehículo. El propietario no le vende su auto a SWIP.

La venta posterior se realiza con un comprador final. La operación se liquida
conforme a la propuesta y al contrato aceptado.

## Problema que resuelve

Vender un automóvil puede tomar semanas o meses. Durante ese tiempo, el
propietario puede:

- necesitar dinero antes de que aparezca el comprador;
- recibir ofertas muy por debajo del precio publicado;
- invertir tiempo en mensajes, citas y negociaciones sin intención real;
- terminar rematando el vehículo por urgencia.

El producto busca darle margen para vender con menos presión mediante la
combinación de liquidez anticipada y acompañamiento comercial.

## Propuesta de valor

> Recibe un adelanto mientras vendes tu auto y deja que SWIP te ayude con la
> comercialización.

La propuesta combina:

1. Un adelanto antes de encontrar al comprador final.
2. Apoyo para promover, negociar y cerrar la venta.
3. Una propuesta formal antes de que el propietario se comprometa.
4. Una alternativa a aceptar una oferta de remate por urgencia.

## Lo que el producto no es

- No es una compra del vehículo por parte de SWIP.
- No debe comunicarse como “te compramos tu auto”.
- No es una compra inmediata ni una oferta de adquisición.
- No debe presentarse como una modalidad del empeño o préstamo vehicular actual.
- No garantiza un adelanto ni un porcentaje antes de evaluar el caso.
- No garantiza el precio o el plazo de venta al comprador final.

La clasificación jurídica y financiera definitiva debe corresponder a los
contratos y textos aprobados. La landing evita asignarle una categoría jurídica
que todavía no esté formalmente confirmada.

## Cliente ideal inicial

Propietarios que cumplan con la mayoría de estos criterios:

- se encuentran en CDMX o Estado de México;
- ya publicaron el automóvil para venderlo;
- necesitan liquidez, pero no quieren rematar la unidad;
- tienen un vehículo reciente de valor medio o alto;
- cuentan con kilometraje razonable y condición comercial;
- tienen documentación completa y verificable;
- están dispuestos a pasar por revisión física y documental.

No es el perfil inicial adecuado si la persona busca venderle directamente el
auto a SWIP, aún no decidió vender, no puede acreditar propiedad o se encuentra
fuera de la cobertura operativa del piloto.

## Flujo de la operación

```text
Prospección outbound
    ↓
Landing del piloto
    ↓
Formulario o WhatsApp
    ↓
Precalificación del propietario y del vehículo
    ↓
Revisión física, documental y de valor libro
    ↓
Propuesta formal
    ↓
Aceptación y contrato
    ↓
Entrega del adelanto
    ↓
Comercialización con apoyo de SWIP
    ↓
Venta a un comprador final
    ↓
Liquidación conforme al contrato
```

## Política de monto

El adelanto puede aproximarse a **65% del precio publicado**, únicamente como
referencia inicial.

No es una cantidad garantizada. El monto definitivo depende de:

- valor libro y referencias de mercado;
- revisión física y condición de la unidad;
- año, versión y kilometraje;
- documentación y acreditación de propiedad;
- vendibilidad estimada;
- condiciones de la propuesta y del contrato.

Forma aprobada de comunicarlo:

> El adelanto puede aproximarse a 65% del precio publicado. Es una referencia,
> no una cantidad garantizada; la propuesta final está sujeta a revisión.

## Mensajería

### Mensaje principal

> Recibe un adelanto mientras vendes tu auto. SWIP nunca compra tu vehículo.

### Mensaje outbound inicial

> Hola, vi que estás vendiendo tu auto. En SWIP podemos evaluar un adelanto de
> alrededor del 65% del precio publicado mientras se vende, y además apoyarte
> con la comercialización. SWIP no compra tu vehículo. ¿Te cuento cómo funciona?

### Lenguaje que sí debe utilizarse

- adelanto;
- mientras vendes;
- comprador final;
- propuesta formal;
- sujeto a evaluación;
- comercialización;
- evitar rematar;
- revisión del vehículo y sus documentos.

### Lenguaje prohibido o que debe evitarse

- “te compramos tu auto”;
- “compra inmediata”;
- “vende tu auto a SWIP”;
- “recibe 65% garantizado”;
- “aprobación inmediata”;
- “precio asegurado”;
- cualquier plazo o costo no confirmado por contrato.

## Arquitectura web implementada

| Elemento | Decisión |
|---|---|
| URL | `/adelanto-venta-auto/` |
| Adquisición | Outbound mediante enlace directo |
| Menú principal | No aparece |
| Descubrimiento interno | Un enlace en el footer |
| Etiqueta del footer | `Adelanto para venta de auto · Piloto` |
| Indexación | `noindex, follow` |
| Sitemap XML | Excluida |
| Chat general de préstamos | Deshabilitado |
| Navegación de la landing | Contextual al producto |
| CTA principal | `Conocer si mi auto aplica` |
| Destino de conversión | WhatsApp de SWIP: `+52 55 5405 5089` |

La baja visibilidad interna es intencional. La landing no tiene como objetivo
descubrir demanda orgánica, sino explicar y convertir tráfico previamente
contactado mediante outbound.

## Contenido de la landing

La página contiene:

1. Hero con propuesta de valor, aclaración de no compra y referencia condicionada
   de 65%.
2. Señales rápidas de liquidez, acompañamiento, claridad y propiedad.
3. Explicación del problema de vender con urgencia.
4. Proceso completo en seis pasos.
5. Perfil de vehículos evaluados durante el piloto.
6. Formulario de evaluación inicial.
7. Preguntas frecuentes y manejo de objeciones.
8. CTA final hacia formulario o WhatsApp.

## Datos capturados

El formulario solicita:

- nombre;
- teléfono;
- correo;
- marca y modelo;
- año;
- kilometraje;
- precio publicado;
- enlace de la publicación;
- ciudad o municipio;
- consentimiento del aviso de privacidad.

Al enviar, la página abre WhatsApp con un mensaje estructurado que incluye los
datos. En esta versión no existe persistencia propia en CRM o base de datos; el
registro operativo queda en la conversación de WhatsApp.

## Analítica implementada

| Evento | Cuándo ocurre | Parámetros principales |
|---|---|---|
| `sale_advance_landing_cta` | Clic en un CTA identificado | `cta` |
| `sale_advance_evaluation_submitted` | Envío válido del formulario | `vehicle_year`, `city` |
| `whatsapp_click` | Clic en cualquier enlace a WhatsApp | Evento global existente |

Identificadores actuales de CTA:

- `sale_hero_form`;
- `sale_hero_process`;
- `sale_final_form`;
- `sale_final_whatsapp`.

## Métricas recomendadas para validar el piloto

### Adquisición y conversión

- prospectos contactados por outbound;
- tasa de clic outbound → landing;
- visitas únicas a la landing;
- clics en CTA;
- formularios enviados;
- conversaciones de WhatsApp iniciadas;
- conversión landing → contacto.

### Calidad comercial

- porcentaje de contactos que ya tienen el auto publicado;
- porcentaje dentro de cobertura;
- porcentaje con documentación completa;
- porcentaje de vehículos que pasa precalificación;
- revisiones físicas agendadas y realizadas;
- propuestas presentadas;
- propuestas aceptadas.

### Viabilidad operativa y financiera

- monto promedio solicitado;
- monto promedio propuesto;
- relación adelanto/precio publicado;
- días desde contacto hasta propuesta;
- días desde adelanto hasta venta final;
- diferencia entre precio publicado y precio de venta;
- costo operativo por caso;
- margen o ingreso por operación;
- incidencias contractuales, documentales o de comercialización.

No existe todavía una línea base. Los objetivos deben establecerse después de
la primera cohorte de tráfico outbound.

## Pendientes antes de escalar

Estos puntos no deben asumirse ni agregarse a la landing sin definición formal:

- naturaleza jurídica exacta del adelanto;
- costos, comisiones, intereses o contraprestaciones aplicables;
- quién conserva, usa o resguarda el vehículo durante la operación;
- seguro, responsabilidades y restricciones de uso;
- exclusividad o mandato para comercializar;
- facultades de SWIP para negociar con compradores;
- precio mínimo y autorización para cerrar la venta;
- plazo esperado y plazo máximo de comercialización;
- qué sucede si el vehículo no se vende;
- cancelación anticipada y devolución del adelanto;
- tratamiento de multas, adeudos, gravámenes y siniestros;
- proceso de transmisión de propiedad al comprador final;
- cálculo y momento de la liquidación final;
- tratamiento fiscal y comprobantes;
- textos legales y contrato aprobados;
- persistencia de leads y seguimiento en CRM.

## Criterios para escalar visibilidad

El producto puede considerarse para navegación principal o promoción en la home
cuando exista evidencia suficiente de:

- demanda outbound repetible;
- casos elegibles en volumen razonable;
- tasa de propuesta y aceptación saludable;
- proceso operativo documentado;
- contratos y responsabilidades cerrados;
- tiempo de venta y economía unitaria aceptables;
- capacidad de seguimiento sin depender únicamente de WhatsApp.

Hasta entonces, debe permanecer como piloto de tráfico dirigido.

## Implementación técnica

| Responsabilidad | Archivo |
|---|---|
| Landing, formulario, FAQs y eventos | `src/pages/adelanto-venta-auto/index.astro` |
| Contexto de navegación y CTA | `src/components/Nav.astro` |
| Enlace global y contexto del footer | `src/components/Footer.astro` |
| Exclusión del sitemap | `astro.config.mjs` |
| Contexto reutilizable de marketing | `.agents/product-marketing.md` |

## Validación técnica al 31 de agosto de 2026

- compilación estática completada correctamente;
- auditoría SEO: 0 errores y 0 advertencias;
- enlaces internos rotos: 0;
- landing marcada como `noindex, follow`;
- landing ausente del sitemap XML;
- una única fuente de descubrimiento interno: footer, por decisión del piloto.

## Verificación en producción al 11 de diciembre de 2026

Commit desplegado: `35e2d86` en `main`.

- `https://swip.mx/adelanto-venta-auto/` responde 200;
- mantiene `noindex, follow`;
- no aparece en `sitemap-0.xml`;
- `/cuanto-me-prestan-por-un-auto-blindado/` y `/como-se-valua-un-auto-blindado/`
  redirigen (301) a su versión en `/blog/` y responden 200;
- `/requisitos/` y la home responden 200.

## Historial de decisiones

### 2026-08-31

- Se confirmó que SWIP jamás compra el vehículo.
- Se definió outbound como canal de adquisición del piloto.
- Se decidió no modificar la navegación principal.
- Se aprobó un único acceso interno desde el footer.
- Se implementó la landing, el formulario a WhatsApp y la medición inicial.
- Se mantuvo la página fuera del índice y del sitemap durante la prueba.
