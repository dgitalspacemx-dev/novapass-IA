# 08. Riesgos, regulación y gobernanza

## Riesgos principales
| Riesgo | Mitigación |
|---|---|
| Marketplace sin suficiente oferta/demanda | Piloto pequeño, oferta ancla y calendario real |
| Competencia establecida | Diferenciación por economía local y servicio al proveedor |
| Fraude en tickets/QR | Tokens únicos, expiración, idempotencia, escaneo auditado |
| Contracargos y reembolsos | Proveedor confiable, políticas claras, reserva operativa |
| Recompensas no financiadas | Presupuesto/cuenta por campaña y límites de emisión |
| Confusión entre puntos y dinero | Comunicación clara, restricciones y revisión legal |
| Custodia o transmisión regulada de fondos | Proveedor autorizado y dictamen antes de operar |
| Exposición de datos personales | Minimización, consentimiento, seguridad y derechos ARCO |
| Dependencia de un proveedor | Plan de salida, exportación y arquitectura desacoplada |
| Mala experiencia en puerta | Pruebas, soporte y plan de contingencia |
| Desinformación de eventos | Verificación de organizador, cambios y comunicación |

## Marco mexicano a revisar
- Ley para Regular las Instituciones de Tecnología Financiera, particularmente definiciones y disposiciones sobre fondos de pago electrónico y programas de lealtad/recompensa.
- Normativa y disposiciones aplicables a instituciones de fondos de pago electrónico y proveedores de pago.
- Ley Federal de Protección de Datos Personales en Posesión de los Particulares y reglas aplicables.
- Ley Federal de Protección al Consumidor, publicidad, precios, términos, cancelaciones y reembolsos.
- Obligaciones fiscales, facturación, comisiones y liquidaciones.
- Reglas de comercio electrónico y contratos con proveedores.
- Normativa sectorial para eventos, recintos, alcohol, transporte, turismo, seguros o actividades reguladas según la categoría.

Este documento no es dictamen legal. Contratar asesoría especializada antes de recibir, custodiar, transferir o emitir valor monetario; antes de comercializar recompensas y antes de procesar pagos reales.

## Distinción crítica de producto
**Pago procesado por tercero:** NovaPass facilita la experiencia y recibe confirmaciones/estados del proveedor.

**Fondos de pago electrónico:** pueden implicar obligaciones y autorización bajo el marco aplicable. No asumir que una etiqueta comercial “cashless” o “wallet” evita regulación.

**Programa de lealtad:** la ley contempla una exclusión condicionada para ciertos derechos de recompensa no convertibles a moneda de curso legal y aceptados dentro de límites/condiciones establecidos. El modelo real debe revisarse contra el texto vigente y la estructura de afiliados.

**Criptoactivo/token:** no es necesario para el MVP y puede añadir riesgos regulatorios, fiscales, tecnológicos y reputacionales.

## Gobernanza documental
Cada decisión nueva debe registrarse con:
- ID y fecha.
- Tema.
- Decisión y estado: propuesta, aprobada, rechazada o en prueba.
- Responsable.
- Evidencia y alternativas.
- Impacto en producto, arquitectura, costos y legal.
- Fecha de revisión.

## Registro inicial de decisiones
| ID | Decisión | Estado |
|---|---|---|
| D-001 | Comenzar con una localidad piloto | Recomendación, pendiente de aprobación |
| D-002 | MVP con catálogo, ticketing, QR y checkout de tercero | Recomendación |
| D-003 | NOVA COIN inicia como recompensa restringida, no moneda comprable/transferible | Recomendación sujeta a dictamen |
| D-004 | NFC se integra vía proveedor/terminal compatible, no se construye desde cero | Recomendación |
| D-005 | Posponer blockchain, red social completa y wallet propia | Recomendación |

## Preguntas que requieren decisión del equipo
1. ¿Cuál es la localidad piloto?
2. ¿Quién es el responsable legal/comercial de NovaPass y qué entidad contratará proveedores?
3. ¿Quién asume atención, cancelaciones y reembolsos?
4. ¿Qué categorías se lanzan primero?
5. ¿Qué presupuesto y equipo existen realmente?
6. ¿Qué proveedor de pagos está disponible y con qué condiciones?
7. ¿Qué regla de recompensa puede financiar cada comercio?
