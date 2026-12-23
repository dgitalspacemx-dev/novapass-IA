# 02. Producto y requerimientos

## Arquitectura funcional propuesta
### A. NOVA DISCOVER / NOVA LOCAL
- Descubrimiento por ubicación actual o ubicación elegida.
- Radio configurable sugerido: 5, 10, 20, 30, 50 y 100 km.
- Filtros por categoría, fecha, precio, distancia, accesibilidad y disponibilidad.
- Mapa y listado; opción de guardar y compartir.
- Categorías iniciales: música, festivales, gastronomía, cultura, arte, teatro, deportes, vida nocturna, wellness, ferias, bazares, talleres, cursos, eventos familiares, turismo y experiencias.

### B. NOVA TICKETS
- Alta de organizador y perfil verificable.
- Creación de evento, sede, fecha, horarios, aforo y políticas.
- Tipos de boleto, cupos, precios, cortesías, códigos promocionales y preventa.
- Checkout, confirmación, ticket QR único y validación de acceso.
- Panel de ventas, lista de asistentes, cortesías, cancelaciones y reembolsos según política.
- Modo de operación en puerta y contingencia sin conectividad, sujeto a diseño antifraude.

### C. NOVA BUSINESS
- Alta de comercio, sucursales y usuarios de equipo.
- Perfil, catálogo, horarios, ubicación y promociones.
- Campañas ligadas a eventos.
- Panel de canjes/recompensas, ventas atribuidas y reportes.
- Gestión de permisos y auditoría.

### D. NOVA CASH / pagos
- Interfaz para iniciar pagos y consultar estados.
- Integración con proveedor de pagos; NovaPass no custodia fondos en la primera fase.
- QR como mecanismo de aceptación inicial cuando sea viable.
- NFC solo a través de proveedor, terminales y capacidades de dispositivo compatibles.
- Reembolsos, conciliación y comprobantes.

### E. NOVA COIN / recompensas
- Saldo de puntos/recompensas no transferibles y no convertibles a efectivo, si el dictamen legal confirma el encuadre.
- Emisión por reglas transparentes: compra elegible, asistencia validada o campaña patrocinada.
- Redención en comercios participantes y bajo condiciones visibles.
- Registro de movimientos, vencimientos, reversos y prevención de abuso.
- No vender monedas ni permitir retiros, transferencias P2P o prometer paridad monetaria en el diseño inicial.

### F. NOVA AI (posterior)
- Recomendaciones de eventos y experiencias por intereses, distancia y fecha.
- Itinerarios y búsqueda conversacional.
- IA no debe reservar ni cobrar sin confirmación explícita del usuario.
- Explicar por qué recomienda; permitir editar preferencias.

## Flujos principales
### Usuario
1. Elige localidad/radio o comparte ubicación.
2. Explora agenda y categorías.
3. Abre detalle y revisa organizador, sede, horario, precio y políticas.
4. Compra con proveedor integrado.
5. Recibe ticket y QR.
6. Presenta QR para acceso.
7. Recibe recompensa elegible o beneficio de campaña.
8. Descubre comercio afiliado y canjea condiciones.

### Organizador
1. Crea cuenta y completa verificación.
2. Registra evento y documentación requerida.
3. Configura boletos, aforo, precios y políticas.
4. Publica y promociona.
5. Monitorea ventas y valida accesos.
6. Consulta liquidaciones y reportes.

### Comercio
1. Se registra y valida datos básicos.
2. Publica sucursal, oferta y promociones.
3. Se afilia a una campaña/evento.
4. Valida canje o pago mediante mecanismo autorizado.
5. Consulta resultados y liquidaciones.

## Alcance recomendado del MVP
**Incluir:**
- Web responsive o PWA inicial.
- Registro/login y perfiles básicos.
- Catálogo de eventos y experiencias con geolocalización/radio.
- Página de detalle y checkout mediante proveedor.
- Ticket QR con identificador único y validación.
- Panel básico de organizador.
- Directorio de comercios afiliados.
- Cupones/recompensas sencillas con reglas y límites.
- Analítica operativa mínima y soporte.

**Excluir inicialmente:**
- Wallet con custodia propia.
- Moneda comprable, transferible o redimible en efectivo.
- NFC propietario o desarrollo de terminal.
- Blockchain, token especulativo y criptoactivos.
- Red social completa, chat, matchmaking y creator economy compleja.
- Conversión de divisas propia, seguros, wearables, IoT y realidad virtual.
- Expansión nacional simultánea.

## Requisitos no funcionales
- Mobile-first, accesibilidad y rendimiento en conexiones móviles.
- Disponibilidad y recuperación documentadas.
- Control de acceso por roles.
- Cifrado en tránsito y reposo donde corresponda.
- Registro de auditoría para compras, reembolsos, accesos y recompensas.
- Protección contra doble escaneo y reutilización de QR.
- Consentimiento y controles de privacidad.
- Monitoreo de errores, pagos fallidos y tiempos de respuesta.

## Criterios de aceptación mínimos
- Un evento publicado aparece dentro del radio y filtros correctos.
- Un pago confirmado genera un ticket único; un pago rechazado no genera ticket válido.
- Un ticket no puede validarse dos veces sin autorización excepcional auditada.
- El organizador puede consultar ventas y asistentes autorizados.
- El comercio puede validar un cupón una sola vez y ver sus reglas.
- Cada movimiento de recompensa tiene origen, fecha, estado y motivo.
- Reembolsos y cancelaciones actualizan ticket, saldos y reportes de forma consistente.