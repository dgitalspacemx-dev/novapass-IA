# 04. Arquitectura técnica propuesta

## Principio
Construir un producto modular con integraciones externas para pagos, mapas, notificaciones y analítica. No iniciar con microservicios si un backend modular bien diseñado resuelve la carga inicial con menor costo operativo.

## Arquitectura lógica
1. Cliente web/PWA mobile-first; app nativa solo cuando la experiencia o capacidades del dispositivo lo justifiquen.
2. API/backend modular.
3. Módulos de identidad, catálogo, eventos, inventario, órdenes, tickets, pagos, comercios, promociones, recompensas y reportes.
4. Base de datos relacional para transacciones y entidades principales.
5. Almacenamiento de imágenes/documentos en object storage.
6. Cola/eventos para notificaciones, emisión de tickets, conciliación y tareas asíncronas.
7. Integraciones: proveedor de pagos, mapas/geocoding, correo/SMS/WhatsApp según consentimiento, analítica y facturación si aplica.

## Entidades principales
- User, UserConsent, Role, Organizer, Business, BusinessLocation.
- Event, EventCategory, Venue, EventSchedule, TicketType, Inventory.
- Order, OrderItem, PaymentIntent, PaymentTransaction, Refund, Settlement.
- Ticket, TicketValidation, EntryDevice.
- Promotion, Coupon, RewardAccount, RewardLedger, RewardRedemption.
- Campaign, CampaignAttribution, Review, SupportCase, AuditLog.

## Reglas transaccionales críticas
- La orden, el pago y la emisión del ticket deben coordinarse mediante estados explícitos.
- No confiar en el retorno del navegador para confirmar pagos; verificar webhook firmado del proveedor.
- Idempotencia para crear órdenes, procesar webhooks, reembolsos y validar tickets.
- Un ticket tiene estado y registro de validaciones; evitar doble entrada.
- Los movimientos de recompensas se guardan como ledger inmutable con reversos compensatorios, no editando el historial.
- Conciliar diariamente pagos, comisiones, reembolsos y liquidaciones.

## Pagos, QR y NFC
### Fase inicial
- Integrar checkout alojado/tokenizado de un proveedor de pagos.
- No almacenar números completos de tarjeta ni datos sensibles de autenticación.
- Usar QR para ticket y, si el proveedor lo soporta, para cobro.
- Mantener separados el QR de acceso y el QR de pago.
### NFC
NFC no es una función que se habilite únicamente con un icono en la app. Requiere compatibilidad del dispositivo/terminal, proveedor adquirente, certificaciones y modalidad de aceptación aplicable. Evaluar aceptación por terminal comercial ya existente antes de desarrollar una solución propia.
### México
Banxico documenta CoDi como plataforma de cobro/pago que utiliza QR y NFC. Evaluar si el flujo aplicable puede resolverse mediante participantes/proveedores habilitados; no asumir acceso directo ni equivalencia con una wallet NovaPass.

## Geolocalización
- Pedir permiso contextual, no al instalar.
- Permitir búsqueda manual de localidad cuando el usuario no comparta ubicación.
- Aplicar filtros geoespaciales por distancia y zona.
- No mostrar ubicación precisa de usuarios a terceros sin autorización.
- Definir radio máximo, orden por distancia y tratamiento de eventos virtuales.

## Seguridad y privacidad
- OAuth/OIDC o solución gestionada; MFA para administradores y organizadores.
- RBAC, segregación de funciones y mínimo privilegio.
- TLS, secretos en gestor seguro, rotación de credenciales.
- Rate limiting, protección de abuso, WAF según exposición.
- Cifrado de datos sensibles y política de retención.
- Logs sin credenciales ni datos de tarjeta.
- Backups probados y plan de recuperación.
- Pruebas de seguridad y respuesta a incidentes antes de escalar.

## Stack tecnológico
No hay stack confirmado en la información disponible. Evaluar alternativas por experiencia del equipo, costo total, ecosistema y velocidad. Candidatos: TypeScript/Node o Python para backend; PostgreSQL para datos transaccionales; React/Next o Flutter/React Native según plataforma. No seleccionar Neo4j/vector DB/blockchain hasta que exista un caso de uso medible.

## Ambientes y calidad
- Desarrollo, staging y producción separados.
- CI/CD, pruebas unitarias, integración y end-to-end.
- Feature flags para despliegues graduales.
- Observabilidad: logs, métricas, trazas y alertas.
- Inventario de dependencias y gestión de vulnerabilidades.
- Documentación de API y decisiones arquitectónicas (ADR).