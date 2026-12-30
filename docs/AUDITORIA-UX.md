# Auditoría UX/UI del formulario de inscripción

## Pantalla auditada

Formulario de inscripción a talleres, antes y después del rediseño.

## Heurísticas de Nielsen

| Heurística | Problema en la versión original | Solución aplicada |
|---|---|---|
| Visibilidad del estado | Al pulsar «ok» no se indicaba si la inscripción se realizó. | Se muestran mensajes de envío, error y éxito. |
| Coincidencia con el mundo real | «ok» y «procesar la solicitud» no explicaban claramente la acción. | Se usan expresiones directas como «Inscribirme» y «Quedaste inscrito». |
| Control y libertad | «Borrar todo» eliminaba datos sin pedir confirmación. | Se solicita confirmar; al cancelar, los datos se conservan. |
| Prevención de errores | Se podía enviar el formulario vacío o con correo inválido. | Los campos son obligatorios y el correo usa validación de formato. |
| Reconocer, no recordar | Los placeholders desaparecían al escribir y no había etiquetas persistentes. | Se añadieron etiquetas visibles asociadas a cada campo. |

## Leyes de usabilidad

- **Fitts:** el botón principal es amplio y tiene al menos 44 px de alto, por lo que es más fácil de localizar y pulsar.
- **Hick:** los talleres se agruparon en tres categorías para facilitar la elección.
- **Miller:** los campos se separaron en dos bloques: datos personales y selección del taller.

## Accesibilidad y diseño visual

Se añadieron etiquetas para los campos, texto alternativo para la imagen y foco visible al navegar con teclado. Los colores de texto y botones mantienen contraste legible. El diseño utiliza variables CSS, un solo título principal y espaciado consistente.

## Capturas

### Antes del rediseño

![Formulario original](capturas/antes.png)

### Después del rediseño

![Formulario rediseñado](capturas/despues.png)

### Resultado de Lighthouse

![Resultado de Lighthouse](capturas/lighthouse.png)

**Puntaje de Accesibilidad:** 100