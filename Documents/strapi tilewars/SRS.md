TileWars – Software Requirements Specification (SRS)

Versión: 4.4 (Aclarada para lectura humana)

Fecha: Febrero 2026

Autor: Daniel (basado en GDD V5, Product Vision V3 y retroalimentación del usuario)

Estado: Draft controlado – Lista para implementación por fases

Cambios en V4.4:

Se agrega sección "Aclaraciones Oficiales de Implementación (Precedencia Alta)" para resolver ambigüedades y contradicciones detectadas en V4.3.

Se normaliza la lectura del documento para equipos mixtos (producto, diseño, backend, frontend, QA y DevOps) con decisiones explícitas.

Se define alcance por fases para evitar sobrecarga del MVP.

Se cierran reglas económicas base en una tabla de decisión única.

Se define criterio oficial para timers, mantenimiento, autenticación, relación de propiedad de casillas y aislamiento de Ghost Mode.

Cambios en V4.3:

Refinado el MODO TIMELAPSE (RF-34) con funcionalidad de reproducción a velocidad variable (cámara rápida), selector de fecha/hora exacta y almacenamiento basado en eventos para máxima fidelidad y eficiencia.

Confirmado que el mantenimiento (RF-27) se calcula sobre el precio real actual con periodicidad quincenal (manteniendo cambios de V4.2).

0. Aclaraciones Oficiales de Implementación (Precedencia Alta)

Importante: Esta sección tiene precedencia sobre cualquier texto previo o posterior que entre en conflicto. Su objetivo es que el documento sea inequívoco para implementación y pruebas.

0.1 Decisión de Alcance por Fases

Fase 1 (MVP real, obligatoria para lanzamiento):

Autenticación y perfiles básicos (RF-01 a RF-03), compra de Coins con PayPal (RF-04 a RF-07), mapa y casillas (RF-08 a RF-14), ataque/defensa incluyendo defensa preparada (RF-15 a RF-24), escudos (RF-25 a RF-26), mantenimiento/economía (RF-27 a RF-28), rankings mínimos (RF-29 básico), moderación básica (RF-30 y RF-31 mínimo operativo).

Fase 2 (post-lanzamiento):

Panel de moderación avanzado (RF-32 completo), optimización de rankings y observabilidad.

Fase 3 (expansión):

Ghost Mode completo (RF-33), Timelapse completo (RF-34), Web Push completo (RF-35), mejoras de UX como modo oscuro persistente full-stack (RF-36).

Regla de priorización:

Si una funcionalidad de Fase 3 bloquea salida de Fase 1, se pospone excepto que exista aprobación explícita de producto.

0.2 Presupuesto y planificación oficial

Presupuesto operativo de referencia para MVP: 50k USD (incluye desarrollo, QA, infraestructura inicial y contingencia).

Nota histórica:

El valor "<3k USD" queda obsoleto y se conserva solo como referencia de una estimación preliminar no vigente.

Tiempo objetivo:

3 meses para Fase 1 con entregables quincenales y control de alcance.

0.3 Tabla oficial de reglas económicas (fuente única)

Todas las operaciones usan Coins enteros y redondeo hacia arriba (math.ceil) en cada cálculo porcentual.

Ataque superado por otro atacante durante ventana de 24h:

La puja superada aplica 50% quema y 50% devolución al atacante superado.

Defensa exitosa al cierre de conflicto (defensor supera oferta máxima final):

La casilla mantiene dueño actual, el precio real sube +10%, el atacante final pierde 70% de su puja y recibe 30% de devolución.

Defensa fallida al cierre:

El atacante final toma propiedad. La puja defensiva final aplicada por el defensor tiene quema del 50% (si existe puja defensiva previa registrada).

Costos de defensa preparada:

El costo porcentual del tipo (instantánea/10min/1h/12h) se descuenta al configurar y es no reembolsable.

Colchón en defensa preparada:

El colchón se debita al configurar. Si la auto-defensa se ejecuta, se consume como puja defensiva. Si no se ejecuta por ser superado, el colchón queda retenido como costo estratégico no reembolsable en MVP.

Mantenimiento:

Se calcula como 10% del precio real de cada casilla y se redondea hacia arriba por casilla.

0.4 Ejemplo oficial corregido de defensa preparada

Ejemplo:

precio_real = 20, tipo instantánea (50%), colchón = 300.

costo_extra = ceil(20 * 0.5) = 10.

total_debito = 10 + 300 = 310.

Esta fórmula aplica exactamente igual para otros tipos reemplazando el porcentaje.

0.5 Temporizadores y precisión

Regla de precisión:

La hora de inicio y cierre del conflicto es exacta por timestamp UTC persistido en base de datos.

Ejecución técnica:

Se permite worker con polling frecuente (por ejemplo cada 1 a 5 segundos) siempre que el cálculo de elegibilidad use timestamps exactos en DB. No se acepta depender únicamente de cron por minuto para cierres sensibles.

Criterio de aceptación:

Desviación máxima observable de resolución: <= 1 segundo respecto al end_timestamp registrado.

0.6 Relación de propiedad de casillas (modelo de datos oficial)

Un usuario puede poseer múltiples casillas.

Relación oficial:

users 1:N tiles (owner_id nullable en tiles).

Nota de implementación:

Cualquier implementación previa 1:1 se considera inconsistente y debe migrarse antes de producción.

0.7 Autenticación y sesión (criterio MVP)

JWT de acceso de vida corta y refresh token rotativo.

Almacenamiento recomendado para frontend web:

cookies httpOnly + secure + sameSite. No almacenar tokens sensibles en localStorage para el camino principal de producción.

Se mantiene rate limiting y bloqueo temporal ante intentos fallidos.

0.8 Mantenimiento quincenal (comportamiento inequívoco)

La evaluación es por casilla y por usuario dentro de una transacción consistente.

Si el usuario no puede cubrir el total de mantenimiento de todas sus casillas en ese ciclo, se aplica abandono total de casillas de ese usuario en ese ciclo (regla dura de economía para simplificar y evitar estados parciales ambiguos en MVP).

Contenido de casilla abandonada:

Se limpia contenido editable, owner_id = null, precio_real = 10, flags de conflicto y defensa reseteados.

0.9 Timelapse (decisión de almacenamiento MVP+)

Se adopta modelo de eventos con snapshot completo por evento relevante en JSONB para simplicidad de reconstrucción y trazabilidad.

Optimización posterior:

Compresión, particionamiento y snapshots de consolidación se tratan como mejora evolutiva, no bloqueo de Fase 1.

0.10 Ghost Mode (aislamiento técnico oficial)

Ghost Mode opera en esquema PostgreSQL separado (ghost_*), con credenciales y permisos separados a nivel de aplicación.

Regla de seguridad:

Ninguna operación ghost puede escribir en tablas productivas. Esta regla debe validarse con tests de integración.

0.11 Web Push (soporte mínimo aceptado)

MVP de push se considera completo con soporte en navegadores Chromium y Firefox de escritorio y Android.

Safari/iOS se clasifica como compatibilidad progresiva (best effort) fuera del criterio de bloqueo de lanzamiento MVP.

0.12 Convención de lectura para humanos

Cuando una sección incluya narrativa extensa y una regla formal, la regla formal prevalece.

Cuando exista duda en interpretación de mecánica, prevalece esta jerarquía:

1) Sección 0 (Aclaraciones Oficiales)
2) Requisitos Funcionales (RF-xx)
3) Apéndices y ejemplos narrativos

1. Introducción
   1. Propósito

Este documento describe los requisitos funcionales y no funcionales del sistema TileWars de forma clara, concisa y verificable, alineados con IEEE 830. Sirve como blueprint para desarrollo, pruebas y validación, asegurando que el producto cumpla con el GDD V5 (mecánicas de juego detalladas, incluyendo fórmulas exactas para valores, quema y recompensas) y Product Vision V3 (modelo de negocio, KPIs como retención diaria >50% y tasa de quema >20% mensual). El enfoque es en requisitos externos (comportamiento observable por el usuario), sin dictar diseño interno específico, pero proporcionando suficiente detalle para que los desarrolladores implementen sin ambigüedades. Cada requisito incluye una explicación precisa de cómo funciona el sistema en escenarios normales y edge, con criterios de aceptación que permiten pruebas unitarias, de integración y de usuario para verificar el cumplimiento exacto.

1. Alcance

Explicación de MVP (Minimum Viable Product): MVP significa "Producto Mínimo Viable". Es la versión inicial del software que incluye solo las funcionalidades esenciales para que el producto sea usable, pueda lanzarse al mercado y valide la idea con usuarios reales. El MVP permite recopilar feedback rápido (por ejemplo, mediante métricas como tasa de retención y engagement en defensas), reducir costos de desarrollo iniciales (enfocándose en el core loop de observar mapa, comprar/atacar/defender casillas) y minimizar riesgos antes de invertir en características avanzadas. En TileWars, el MVP se enfoca en probar la adopción y monetización básica a través de mecánicas como ataques múltiples y defensas preparadas, permitiendo iteraciones basadas en datos de uso reales (ej. si las defensas instantáneas generan más quema de Coins). El lanzamiento del MVP debe incluir monitoreo de KPIs como número de ataques diarios y tasa de quema para decidir expansiones.

Incluye (MVP – Fase 1):

Mapa público interactivo 10×10 con Zona VIP, incluyendo visuales como titilación en casillas atacadas.

Registro / login de usuarios con verificación segura.

Compra de Coins mediante PayPal, con historial detallado.

Compra, ataque (con soporte para múltiples pujas superables durante las 24 horas), defensa manual y preparada (con tipos por tiempo, costos porcentuales y colchón), y protección de casillas mediante escudos (duración de 1 hora hasta máximo 7 días/168 horas).

Sistema de rachas (streaks), historial de conflictos y visualización pública de datos como precio real.

Conflictos con ventana exacta de 24 horas, resolución automática de pujas múltiples y ejecución de defensas preparadas según triggers temporales.

Mantenimiento quincenal automático con redondeo hacia arriba y abandono de casillas si saldo insuficiente.

Rankings públicos calculados con precisión (valor acumulado, rachas máximas, conteo de defensas) y perfiles de usuario básicos con lista de casillas.

Moderación básica de contenido, incluyendo filtros automáticos y panel admin.

Notificaciones in-app y email para eventos clave como nuevas pujas altas, triggers de defensa que requieren repuja manual, y expiraciones de escudos.

Entorno simulado admin-only (Ghost Mode) se planifica para Fase 3 y no bloquea el lanzamiento MVP.

Fuera del alcance del MVP:

Aplicación móvil nativa (aunque el web será fully responsive para mobile, con pruebas en dispositivos Android/iOS para asegurar usabilidad en pantallas pequeñas, como zoom en mapa y modales adaptativos).

Chat o mensajería entre usuarios (para evitar complejidades de moderación adicional y toxicidad en MVP; se evaluará en fases posteriores si feedback indica necesidad).

Subastas / mercado secundario de ítems (como escudos especiales o boosts, que se agregarán en Fase 2 una vez validada la economía básica).

Expansión del mapa más allá de 10×10 (el mapa fijo promueve escasez inicial; expansiones se basarán en métricas de engagement >50% retención).

Integraciones avanzadas (ej. login con redes sociales más allá de Google, o API externa para rankings globales o sharing en X/Twitter).

Análisis avanzado de datos (dashboards admin detallados con gráficos; en MVP, solo logs básicos para quema y transacciones).

Ghost Mode completo, Timelapse completo y Web Push avanzado cross-browser (se entregan en Fase 3 según la sección 0).

1. Definiciones, Acrónimos y Abreviaturas

Tile / Casilla: Unidad básica del mapa (1×1), representando un activo digital con atributos específicos como imagen (formato PNG/JPG, tamaño máximo 500×500 px, subida validada para no exceder límites de almacenamiento), mensaje público (hasta 140 caracteres, filtrado para contenido ofensivo), enlaces externos (hasta 3, verificados para ser HTTPS válidos y no maliciosos), valor actual (entero calculado con fórmula precisa y redondeo), racha (tiempo continuo de posesión calculado como diferencia de timestamps desde el último cambio de dueño, mostrado en formato legible como "7 días 3 horas"), y historial de conflictos (array o JSONB en DB con entradas de dueños previos, fechas de cambios y pujas asociadas, limitado a las últimas 10 para optimización de carga).

Coins: Moneda virtual interna no retirable (siempre enteros indivisibles para evitar complejidades decimales), usada exclusivamente para transacciones de juego como pujas, costos de defensas preparadas, escudos y mantenimiento; saldo almacenado en DB con transacciones atómicas para prevenir inconsistencias.

VIP Zone: Centro 5×5 del mapa (posiciones fijas: filas 3-7, columnas 3-7 en grilla 0-indexed), con multiplicador exacto ×2 en valor (aplicado en cálculos de pujas y visuales, como borde dorado hexadecimal #FFD700 y tooltip explicativo "Zona VIP: Multiplicador ×2 en valor y visibilidad, atrayendo más ataques").

Streak / Racha: Tiempo continuo de posesión de una casilla, calculado automáticamente en backend como diferencia entre timestamp actual y 'streak\_start' en DB (reseteado a current\_timestamp al cambio de dueño); mostrado en UI con precisión de horas/días para prestige, y usado en rankings (máxima racha por usuario).

PayPal: Pasarela de pago internacional para compras de Coins con dinero real, integrada vía REST API con webhooks para confirmaciones asíncronas (manejo de escenarios como pagos fallidos con reintentos automáticos x3 y logs para auditoría). Compatible con vendedores en Colombia y compradores globales.

PostgreSQL: Base de datos relacional principal para integridad de datos (usando constraints como unique para usernames, foreign keys para owners en tiles, y triggers para cálculos automáticos como rachas o quema).

AWS: Amazon Web Services, plataforma de hosting para servidores (EC2 para compute escalable), almacenamiento (S3 para imágenes estáticas con CDN para baja latencia), y escalabilidad (Auto Scaling Groups para manejar picos de usuarios durante eventos de ataques masivos).

Next.js: Framework basado en React para frontend, con soporte para SSR (Server-Side Rendering para SEO y carga inicial rápida), rutas dinámicas (ej. /map/[tileId] para modales), y optimización de imágenes (usando next/image para lazy loading y compresión automática).

Redondeo Estándar: Todos los cálculos decimales (ej. porcentajes en costos de defensas, quema, +10% valor) se redondean hacia arriba al entero más cercano usando math.ceil (ej. 6.1 → 7, 6.9 → 7, 6.0 → 6) para mantener Coins como enteros indivisibles, consistencia en economía y prevención de fracciones que compliquen DB/transacciones; aplicado en backend para precisión.

Defensa Preparada: Mecánica pasiva donde usuario deposita costo % + colchón Coins por adelantado; trigger temporal ejecuta auto-puja si condiciones cumplidas, con notificaciones para repuja manual si superado.

Colchón: Monto fijo en Coins depositado en defensa preparada para puja automática (mínimo 1, máximo ilimitado pero validado contra saldo); no revelado públicamente para estrategia.

Precio Real: Valor actual de la casilla para atacar (último valor transaccional: compra inicial 10, o última puja exitosa en ataque/defensa, +10% por defensas con redondeo). Es la base para el cálculo del mantenimiento quincenal.

Titilación: Animación visual (CSS keyframes blink o glow, duración 1s loop) en casillas bajo ataque para indicar urgencia, desactivable en settings para accesibilidad (WCAG).

1. Referencias

TileWars GDD V5 (detalles de mecánicas, ej. valor base 10 Coins, quema 20% en defensas exitosas, fórmulas exactas como valor nuevo = redondeo\_up(actual \* 1.1)).

TileWars Product Vision & Overview V3 (modelo de negocio, KPIs como retención diaria >50%, tasa de quema >20% mensual, y enfoque en viralidad inicial mediante mecánicas emocionantes como defensas preparadas).

IEEE Std 830-1998: Recommended Practice for Software Requirements Specifications (guía para estructura clara, requisitos verificables y trazabilidad).

Documentación PayPal REST API (para integración de pagos, incluyendo manejo de webhooks para confirmaciones asíncronas y errores como fondos insuficientes).

WCAG 2.1 y GDPR (para accesibilidad en visuales como titilación, y privacidad en datos como colchón no revelado).

AWS Documentation (para hosting, escalabilidad y servicios como SES para emails notificaciones en defensas).

1. Visión General

Este SRS está organizado en: Introducción (visión general y propósito detallado), Descripción General (contexto del producto, funciones con explicaciones paso a paso, clases de usuarios con características específicas), Requisitos Específicos (detallados funcionales con subsecciones para mecánicas complejas como defensas, no funcionales con métricas cuantificables, interfaces externas con ejemplos de endpoints/UI), Suposiciones/Dependencias/Restricciones (incluyendo escenarios edge), y Apéndices (glosario extendido, modelos de análisis con diagramas textuales/UML simples, y lista TBD para ítems pendientes). Cada requisito es trazable a fuentes (ej. GDD sección), verificable con criterios de aceptación (incluyendo tests sugeridos como unitarios para redondeo o integración para pujas concurrentes), y priorizado (Alta para core como ataques, Media para secundarios como rankings) para guiar desarrollo secuencial en MVP.

1. Descripción General
   1. Perspectiva del Producto

TileWars es una plataforma web gamificada de "guerra por territorio" con escasez digital fija (mapa 10×10), enfocada en competencia pública mediante pujas múltiples en ataques y defensas preparadas para añadir estrategia y emoción. El sistema debe ser escalable para 10.000 usuarios iniciales, con enfoque en monetización vía Coins (ventas reales mediante PayPal) y quema automática para controlar inflación (objetivo >20% mensual). Las mecánicas como defensas con triggers temporales y visuales como titilación promueven engagement (retención >50%), mientras el entorno simulado facilita marketing inicial para viralidad (ej. videos mostrando dinámicas ficticias). El MVP valida estas mecánicas con datos reales, permitiendo iteraciones (ej. ajustar porcentajes de costos si quema es baja).

1. Funciones del Producto

Autenticación segura y perfiles personalizados: Funciona permitiendo registro/login con verificación, y edición de perfil con vistas detalladas de saldo y casillas; en escenarios edge como email duplicado, rechaza con mensaje específico.

Compra y gestión de Coins con pagos reales: Integra PayPal para transacciones, debitando en tiempo real y manejando fallos con reintentos; historial permite auditoría usuario.

Mapa interactivo con filtros y visuales detallados: Carga dinámica con WebSockets para updates real-time, incluyendo titilación para ataques activos; filtros client-side para eficiencia.

Compra inicial y edición de casillas: Débito atómico para propiedad, con edición moderada para contenido; edge: si imagen inválida, rechaza upload.

Ataques con pujas múltiples superables, defensa manual y preparada: Permite cadena de pujas durante 24h, con quema/devueltas precisas; defensas preparadas agregan pasividad con costos upfront y triggers.

Protección temporal vía escudos: Bloqueo temporal con countdown, notificando expiración; edge: si ataque intentado durante escudo, rechaza con mensaje.

Mantenimiento y quema automática para economía dinámica: Cron jobs quincenales para débito/redondeo, abandonando casillas si insuficiente; logs para rastreo quema.

Rankings calculados en tiempo real para prestigio: Queries optimizadas para tops, con actualizaciones periódicas; visuales en UI con enlaces.

Moderación para contenido legal: Filtros auto + manual, con reportes y panel admin; incluye entorno simulado para marketing no real.

[NUEVO] Ghost Mode: Entorno simulado avanzado para marketing, con gestión completa de usuarios ficticios y grabación de video.

[NUEVO] Modo Timelapse: Visualización histórica de la evolución del mapa con control de velocidad, salto a fecha/hora exacta y reproducción continua basada en eventos.

[NUEVO] Web Push Notifications: Notificaciones push en el navegador para eventos críticos del juego.

1. Clases de Usuarios y Características

Visitante (no registrado): Acceso limitado a visualización del mapa público, rankings y modales de casillas (sin interacción como pujas o ediciones); características: Puede ver titilación en ataques y precio real para generar FOMO y motivar registro; en edge, si intenta acción restringida, redirige a login con mensaje "Regístrate para competir".

Jugador Registrado: Pleno acceso a compras de Coins, configuración de defensas preparadas, ataques/defensas, edición de casillas y perfiles; características: Recibe notificaciones personalizadas (ej. "Tu defensa preparada fue superada – repuja ahora") para mantener engagement; en edge, si saldo insuficiente para colchón, bloquea configuración con alerta específica.

Administrador (rol interno): Herramientas para moderación (eliminar contenido, bans) y entorno simulado (configurar datos ficticios como pujas/titilación para videos); características: Acceso restringido vía auth elevada, con logs de acciones para auditoría; en edge, simulación no afecta DB real, usando schema separado.

1. Entorno Operativo

Plataformas: Web browsers modernos (Chrome v100+, Firefox v95+, Safari v15+; mobile/desktop con pruebas para iOS 15+ y Android 10+ para asegurar responsividad en mapa y modales).

OS: Agnóstico (hosting AWS asegura compatibilidad cross-platform).

Conexión: Internet estable (>1Mbps para real-time WebSockets en updates de pujas); en edge de conexión pobre, fallback a polling cada 5s para mapa.

1. Restricciones de Diseño e Implementación

Tech stack fijo: Frontend React con Next.js (para SSR en páginas como mapa, rutas dinámicas para modales, y optimización de animaciones como titilación vía CSS keyframes); Backend Node.js (para APIs RESTful con validaciones en pujas y cron jobs para timers/maintenance); DB PostgreSQL (con indexes en tiles para queries rápidas en rankings y locks row-level para pujas concurrentes).

Coins como enteros (no decimales); redondeo estándar aplicado en todos cálculos para consistencia (ej. en costos % de defensas, implementado en backend con math.ceil para precisión numérica).

No soporte offline; todo en nube AWS (EC2 para compute, S3 para assets como imágenes con expiración automática si moderadas).

Cumplir GDPR para datos EU (consentimiento explícito en registro para emails notificaciones); no retiros de Coins para evitar regulaciones financieras como KYC.

Implementación de titilación: Usar CSS no obstructivo (opacity 0.5-1 loop 1s), con opción disable en settings para usuarios con sensibilidad (cumpliendo WCAG).

1. Documentación de Usuario

Guías in-app: Tutorial onboarding paso a paso (ej. "Cómo configurar una defensa preparada: Selecciona tipo tiempo, ingresa colchón – costo débito inmediato X% + colchón") y FAQs detalladas sobre mecánicas (ej. "Qué pasa si oferta supera colchón: Defensa auto no ejecuta, recibe notificación para repuja manual dentro de restantes 24h").

Términos y Condiciones: Incluidos en registro, explicando no gambling (Coins no retirable, quema para equilibrio), moderación de contenido y aceptación de redondeo hacia arriba en cálculos.

1. Suposiciones y Dependencias

Suposiciones: Usuarios aceptan redondeo hacia arriba como regla de juego (documentado en FAQs); colchón en defensas no revelado para mantener estrategia (privacidad DB); titilación motiva defensa sin sobrecargar UI (pruebas A/B en MVP).

Dependencias: Disponibilidad de PayPal para pagos (fallback mensaje error si downtime, con reintentos); AWS uptime para crons (ej. timers 24h exactos usando Lambda para precisión); email service (AWS SES) para notificaciones críticas como "Defensa superada – acción requerida".

Restricciones: Presupuesto MVP de referencia 50k USD (enfocado en core como defensas para quema alta y calidad operativa); tiempo desarrollo 3 meses (priorizando RF Alta como ataques múltiples).

1. Requisitos Específicos

Prioridad: Alta para core (ataques/defensas con múltiples pujas y preparadas); Media para secundarios (rankings, simulado). Cada RF incluye funcionamiento exacto paso a paso, escenarios edge, integraciones técnicas y criterios de aceptación detallados para tests.

1. Requisitos Funcionales
   1. Autenticación y Perfiles

RF-01: Registro con email + contraseña o OAuth (Google como mínimo). Funcionamiento: Usuario ingresa email/contraseña (validación client-side: contraseña 8+ chars con mayús/minús/número/simbolo); backend verifica uniqueness email/username, envía email verificación (enlace con token expiración 1h); al click, activa cuenta y redirige a login. Edge: Email duplicado – rechaza con "Email ya registrado"; enlace expirado – reenvía nuevo. Integración: Insert en DB users con hash bcrypt. Prioridad: Alta. Criterio de aceptación: Test unitario para validaciones; integración para email (Mock SES); usuario verifica cuenta en <5 min. Trazable a GDD 15 (moderación usuarios).

RF-02: Login / logout seguro con JWT. Funcionamiento: Credenciales validadas backend, genera access token de vida corta + refresh token rotativo; frontend usa cookies httpOnly/secure/sameSite para sesión web principal; logout invalida sesión y refresh token server-side. Edge: Credenciales inválidas – 3 intentos max antes rate limit 5min; sesión expirada – auto-logout con redirect. Integración: Middleware auth en APIs. Criterio: Test seguridad (sin exposición de tokens sensibles en JS de cliente); performance <200ms login.

RF-03: Perfil básico editable: nombre de usuario único (validado en tiempo real via API check), avatar (subida imagen, resize a 200x200, almacenar S3 URL), saldo de Coins (query DB real-time), lista de casillas poseídas con rachas (orden por valor descendente), historial de transacciones (paginado 10 por página). Funcionamiento: Edición envía PATCH API, actualiza DB atómico; vista carga via GET con cache 1min. Edge: Username tomado – alerta inmediata; imagen >2MB – rechaza con error específico. Integración: WebSockets para update saldo post-transacción. Criterio: Test UI (carga <2s); paginación funcional; trazable a GDD 12 (prestigio visible).

1. Compra de Coins

RF-04: Integración con PayPal para procesar pagos en dinero real y acreditar Coins. Funcionamiento: Usuario selecciona paquete (ej. 100 Coins por $1), backend crea orden PayPal y devuelve URL de aprobación; usuario completa pago en PayPal; al aprobación/captura, webhook backend recibe evento, valida firma, acredita Coins en DB (transacción atómica con lock user), envía email confirmación. Edge: Pago fallido o cancelado – mensaje "Intenta de nuevo"; webhook delay – queue para procesamiento asíncrono. Integración: PayPal REST API / @paypal/checkout-server-sdk. Prioridad: Alta. Criterio: Test webhook mock (confirmación <10s); auditoría logs para fraude. Trazable a Product Vision 10 (ingresos principales).

RF-05: Paquetes predefinidos (ej. 100 por $1, 500 por $4, 2000 por $15, 10000 por $50) con opción de cantidad personalizada (mínimo 100, máximo 100000 por transacción para prevención abuso). Funcionamiento: Calcula precio proporcional (ej. $0.01 por Coin base), muestra preview; custom ingresa cantidad, valida entero. Edge: Cantidad inválida – alerta client-side. Criterio: Test pricing accuracy.

RF-06: Al éxito de transacción, acreditar Coins en <10 segundos y enviar email de confirmación con detalles (monto, Coins, fecha). Funcionamiento: Webhook/capture trigger update DB + email queue. Edge: Downtime PayPal – fallback manual check API. Criterio: Latency test <10s.

RF-07: Historial de compras en perfil: fecha, monto real (ej. $5), Coins obtenidos, status (éxito/fallido). Funcionamiento: Query DB transactions filtrada por user\_id, orden descendente, paginado si >10. Edge: No compras – mostrar "Aún no has comprado Coins". Criterio: Test paginación; trazable a GDD 8 (Coins como poder).

1. Mapa y Visualización

RF-08: Mapa interactivo 10×10 responsive con zoom (pinch/scroll), pan (drag) y clics para seleccionar casillas (usando React canvas o grid CSS para rendimiento). Funcionamiento: Carga inicial fetch todas casillas desde API /map, renderiza grid con posiciones fijas; updates real-time vía WebSockets (ej. cambio dueño envía broadcast a subscribers). Edge: Conexión lenta – fallback a skeleton loading; zoom max x5 para detalle. Integración: Next.js pages para /map. Prioridad: Alta. Criterio: Test mobile (no lag en pan); carga <3s. Trazable a GDD 5 (mapa vivo).

RF-09: Al seleccionar casilla, mostrar modal con: imagen (500×500 px, lazy load), mensaje (140 chars), enlaces (clickables, open new tab), dueño actual (enlace a perfil), valor actual/precio real (mostrado prominentemente como "Precio para atacar: X Coins"), racha (calculada como diff(timestamp now - streak\_start), formato "X días Y horas"), historial de conflictos (lista paginada de entradas: "Dueño previo Z en fecha W con puja V"), si está siendo atacada (titilando la imagen en modal con misma animación que en mapa), y si tiene defensa preparada activa (texto "Defensa preparada: Sí" sin revelar colchón/tiempo para mantener estrategia y privacidad). Funcionamiento: Modal abre via state Next.js, fetch detalles específicos via API /tiles/{id}; close on esc/click outside. Edge: Casilla libre – ocultar dueño/racha; historial vacío – mostrar "Nueva casilla". Integración: Tooltip/hover para racha en mapa. Criterio: Test modal load <1s; accesibilidad (aria-label para titilación: "Casilla bajo ataque"). Trazable a GDD 6 (casillas como activos).

RF-10: Filtros avanzados: por rango de valor (input min/max), por racha mínima (select días/horas), por estatus VIP (toggle), por dueño (búsqueda text con autocomplete). Funcionamiento: Client-side filtering en array casillas cargado; apply button para refresh if needed. Edge: No matches – mostrar "No casillas encontrados". Criterio: Test performance (filter <100ms).

RF-11: Casillas VIP con borde dorado (#FFD700) y tooltip "Zona VIP: ×2 valor y visibilidad". Funcionamiento: Aplicar class CSS condicional basado en posición; multiplicador ×2 en UI (ej. valor mostrado como "20 (×2 VIP)"). Edge: Hover mobile – tap for tooltip. Criterio: Visual test en browsers.

RF-11.1: [Nuevo] Titilación animada en casillas bajo ataque activo (durante 24h periodo). Funcionamiento: Al iniciar ataque, set flag 'attacked' en DB tile; frontend aplica CSS keyframes (opacity 1 to 0.5 loop 1s infinite alternate) solo si flag true; animación sutil para no distraer, pero crear urgencia visual que motive defensa inmediata. Edge: Ataque resuelto – stop animación inmediatamente; accesibilidad – opción disable en settings (almacenar en user prefs DB). Integración: WebSockets para toggle flag real-time. Prioridad: Alta. Criterio: Test animación (no CPU heavy); user feedback en MVP para ajuste duración. Trazable a marketing needs (urgencia FOMO en GDD 3).

1. Compra y Propiedad Inicial

RF-12: Para casilla libre, compra directa por 10 Coins (valor base fijo). Funcionamiento: Usuario selecciona casilla libre (flag 'owner\_id' null en DB), confirma en modal con preview "Costo: 10 Coins", débito atómico (check saldo >=10, update owner\_id = user\_id, set streak\_start = now, insert transaction log); broadcast update mapa via WebSockets. Edge: Saldo insuficiente – alerta "Compra Coins primero" con link a compra; casilla no libre – rechaza. Integración: Lock row tile para prevent race conditions. Prioridad: Alta. Criterio: Test transacción (rollback if fail); performance <500ms. Trazable a GDD 7 (propiedad inmediata).

RF-13: Al comprar, asignar propiedad inmediata, actualizar mapa en real-time para todos (usando WebSockets para push updates a subscribers conectados). Funcionamiento: Post-compra, trigger DB update precio real = 10, broadcast event 'tile\_updated' con nuevo owner y visuales. Edge: Multi-usuarios simultáneos – lock asegura solo uno gana. Criterio: Test concurrent (simular 100 users).

RF-14: Permitir edición de casilla poseída: subir imagen (validar PNG/JPG <500KB, no ofensivo via filter AI if available), mensaje (140 chars, escape HTML), enlaces (3 max, validar URL). Funcionamiento: PATCH API /tiles/{id}, update DB, broadcast change. Edge: Edición durante ataque – permitir, pero notificar "Cambios visibles durante conflicto". Criterio: Test moderación (rechazo si enlace malware).

1. Ataque y Defensa (Mejorado con Múltiples Atacantes)

RF-15: Ataque en casilla no libre/no escudada: Puja inicial mínima = precio real +1 Coin. Funcionamiento: Usuario ingresa puja (validate > precio real +1 and saldo >= puja), débito atómico, set flag attacked=true, start timer 24h UTC (store start\_timestamp in DB tile), notificar dueño (email/in-app: "Tu casilla [id] atacada por [user] con puja X – defiende en 24h"), init oferta\_max = puja. Edge: Puja insuficiente – rechaza client-side; casilla propia – bloquear. Integración: Cron check expiración cada min. Prioridad: Alta. Criterio: Test débito (saldo update); notificación delivery <1min.

RF-16: Durante 24h, múltiples atacantes pujan > oferta\_max actual. Funcionamiento: Nueva puja > oferta\_max: Débito, update oferta\_max, notificar atacante previo (email/in-app: "Superado – 50% quemado [redondeo up], 50% devuelto"), quema 50% puja previa (insert log burn), devuelve 50% (update saldo previo). Edge: Pujas concurrentes – row lock DB para serializar; puja = max – rechaza "Debe superar". Criterio: Test chain pujas (3 atacantes, verify quema/devuelta exacta).

RF-17: Temporizador exacto 24h UTC (usando cron jobs o timers en backend para precisión). Funcionamiento: Al start, set end\_timestamp = start + 86400s; cron every min check tiles with end < now, resolve. Edge: Server restart – persist timers in DB. Criterio: Test accuracy (±1s).

RF-18: Defensa: Dueño puja > oferta\_max durante 24h (puede repujar si atacantes suben). Funcionamiento: Ingresar puja, débito, update defensa\_puja if > actual; notificar si cambia. Edge: Dueño offline – rely on defensas preparadas. Criterio: Test repuja (update oferta).

RF-19: Al expirar 24h: Resolve vs oferta\_max. Funcionamiento: If defensa\_puja > oferta\_max: Éxito – keep owner, +10% precio real (nuevo = redondeo\_up(actual \* 1.1)), devolución 50% oferta\_max a defensor (redondeo up), atacante final pierde 30% devuelto (redondeo up, 70% quemado, log insert); reset attacked=false, stop titilación. If defensa falla: Atacante max gana (update owner, reset racha=now, notificar perdedor), defensor pierde 50% su puja quemado (redondeo up). Edge: Empate – atacante gana (prioridad ofensiva). Integración: Atómico transaction. Criterio: Test escenarios (multi-atacantes, devuelta exacta). Trazable a GDD 9.

RF-20: Bloquear pujas si escudo activo o defensa preparada resuelve auto. Funcionamiento: Pre-check flag escudo/defensa; if true, rechaza ataque. Edge: Escudo expira durante periodo – allow pujas post-expiración.

Flujo Textual Detallado (UML-like): [Seleccionar casilla no escudada] → [Ingresar puja > precio\_real +1] → [Débito Coins, set attacked=true, start 24h timer, notificar dueño, set oferta\_max] → [Loop: Nueva puja > max? Débito, update max, quema/devuelve 50/50 previo, notificar superado] → [Dueño: Contra-puja > max] → [Expiración: If defensa > max: +10% precio, 50% max a defensor, 30% devuelto atacante, quema 70%; Else: Transfer owner, 50% puja defensor quemado, reset racha/titilación].

1. Defensas Preparadas (Subsección)

RF-21: Configuración de defensa preparada en casilla propia (solo una activa por casilla, overwrite if reconfig). Funcionamiento: Usuario selecciona tipo tiempo (instantánea/10min/1h/normal 12h), ingresa colchón (mínimo 1 Coin, validate entero >0), calcula costo\_extra = redondeo\_up(precio\_real \* porcentaje\_tipo); total\_débito = costo\_extra + colchón; if saldo >= total, débito atómico, store in DB (tile\_defensa: tipo, colchón, configured\_at); set flag defensa\_active=true. Edge: Saldo insuficiente – rechaza con "Añade Coins"; casilla atacada – bloquear config durante periodo. Integración: Update tile row. Prioridad: Alta. Criterio: Test cálculo (ej. precio 20, instantánea: 10 + 300 = 310 débito). Trazable a GDD 9 (defensa rentable).

RF-22: Costos y Tipos Débito Inmediato: Instantánea (trigger al inicio ataque): 50% precio\_real (redondeo up) + colchón; funciona debitando upfront para alta protección inmediata. 10 min: 20% + colchón; trigger after 600s from ataque start. 1 hora: 2% + colchón; trigger after 3600s. Normal (12h): 0% extra + colchón; trigger after 43200s. Funcionamiento: Porcentajes basados en precio\_real (último transaccional); débito no reembolsable (quema implícita para economía). Edge: Precio\_real 0 (nueva) – use base 10. Criterio: Test each tipo (verify débito exacto).

RF-23: Al Trigger (tiempo desde inicio ataque): Check if oferta\_max <= precio\_real + colchón: If yes, ejecuta auto-defensa (set defensa\_puja = colchón, resolve as éxito: +10% precio\_real, 50% oferta\_max devuelto a defensor (redondeo up), atacante pierde 30% devuelto/70% quemado); notify "Defensa auto exitosa". If no: No ejecuta, cancel flag auto, notify dueño (email/in-app: "Oferta supera colchón [oferta\_max] – Repuja manual > X o pierde en restantes Y horas"); allow manual repuja. Edge: Trigger durante expiración – resolve immediate if condición cumplida; no trigger if no ataque. Integración: Timer per tile (DB cron check). Criterio: Test scenarios (superado: notificación <1min, no auto-win; no superado: auto-resolve).

RF-24: Visual en Modal: "Defensa preparada: Sí" si active (sin revelar tipo/colchón para privacidad y estrategia). Funcionamiento: Fetch flag from DB in modal load. Edge: Inactive – ocultar texto.

1. Escudos

RF-25: Compra de escudo para casilla propia: Duración seleccionable de 1 hora hasta máximo 168 horas (7 días), costo variable = redondeo\_up(5 \* horas). Funcionamiento: Usuario elige duración (select dropdown horas), validate saldo >= costo, débito atómico, set escudo\_start = now, escudo\_end = start + (horas\*3600s) in DB; while end > now, flag escudo\_active=true, bloquear ataques con mensaje "Escudada hasta [end]". Edge: Duración inválida – default min/max; escudo expira – notify 1h before (email/in-app: "Escudo expira pronto – renueva"). Integración: Cron check expiración, WebSockets for flag update. Prioridad: Media. Criterio: Test countdown UI accuracy (±1min); block ataque test. Trazable a GDD 10 (protección temporal).

RF-26: Durante escudo activo: La casilla no puede ser atacada (pre-check in ataque API, rechaza with error). Funcionamiento: Query flag before puja; visual icon escudo in casilla/modal with countdown (format "Restante: X horas Y min"). Edge: Ataque attempt – log for abuse detection. Criterio: Test integration (no timer start if escudo).

1. Mantenimiento y Economía

RF-27: Cron job quincenal (cada 15 días, por ejemplo los días 1 y 15 de cada mes a las 00:00 UTC): Para cada casilla poseída, calcular mantenimiento = redondeo\_up(precio\_real\_actual \* 0.1), débito from saldo owner.

Funcionamiento: Query all tiles with owner\_id not null, group by owner, batch débit (atómico per user to avoid partial fails), if saldo < total, abandon all insuficientes (set owner\_id=null, delete content, reset precio\_real=10, notify "Casillas abandonadas por mantenimiento").

Edge: Mes con 28 días – use date\_trunc('month') in PostgreSQL? Nota: Al ser quincenal, se ejecutará independientemente de la duración del mes; se recomienda programar los jobs para los días 1 y 15 usando expresiones cron (0 0 1,15 \* \*).

Integración: Lambda AWS for cron. Prioridad: Alta.

Criterio: Test batch (100 tiles, verify débito/redondeo); log quema if abandono. Trazable a GDD 11 (anti-inflación).

RF-28: Registro de quema: Para cada quema (ej. 20% en defensas exitosas, 50% puja superada en ataques, 50% colchón fracaso defensa), insert log with type, amount (redondeo up), user\_id, timestamp, reason (JSON details).

Funcionamiento: Trigger DB post-transacción; aggregate for KPIs (query sum quema mensual). Edge: Quema 0 (exacto) – skip log. Criterio: Test aggregate >20% target.

1. Rankings y Prestigio

RF-29: Rankings públicos (actualizados cada 15 minutos vía cron):

Top por Valor Acumulado: Calculado como suma exacta de precio\_real actual de todas las casillas poseídas por usuario (query SQL: SELECT user\_id, SUM(precio\_real) AS total FROM tiles GROUP BY owner\_id ORDER BY total DESC LIMIT 10); mostrado con nombre, total, enlace perfil. Funcionamiento: Cron fetch, cache in Redis for fast load; update on tile changes via trigger. Edge: Empate – order by user\_id asc.

Top Rachas: Máxima racha actual entre todas casillas del usuario (query: SELECT user\_id, MAX(EXTRACT(epoch FROM now() - streak\_start)/3600) AS max\_racha FROM tiles GROUP BY owner\_id ORDER BY max\_racha DESC LIMIT 10; convertido a días/horas). Funcionamiento: Real-time calc on query for accuracy. Edge: Rachas 0 – exclude.

Top Defensas: Conteo total histórico de defensas exitosas por usuario (query from logs/transactions: SELECT user\_id, COUNT(\*) FROM logs WHERE type='defensa\_exitosa' GROUP BY user\_id ORDER BY COUNT DESC LIMIT 10). Funcionamiento: Increment on resolve éxito. Edge: No defensas – show 0.

Prioridad: Media. Criterio: Test queries (accuracy with 1000 tiles); paginado if >10 (next page load <1s); visual UI table with links. Trazable a GDD 12 (progresión visible).

1. Moderación

RF-30: Filtro automático al subir contenido (imagen/mensaje/enlaces): Usar regex for palabras ofensivas/spam, validar enlaces no malware (check domain blacklist). Funcionamiento: Pre-save check backend, reject with error específico (ej. "Mensaje contiene contenido prohibido"). Edge: Imagen analysis – optional ML if available post-MVP. Criterio: Test positive/negative (reject 100% matches).

RF-31: Botón de reporte en cada casilla/modal: Enviar a cola moderación with motivo (select: ofensivo, spam, ilegal) and reporter\_id. Funcionamiento: POST API, insert queue DB, email admin "Nuevo reporte". Edge: Self-report – allow but log for abuse. Criterio: Delivery <1min.

RF-32: Panel admin (acceso restringido via role check): Listar reportes paginados (orden por fecha), ver casilla details, acción: eliminar contenido (update tile to default, notify owner "Contenido moderado"), ban temporal (set user flag banned\_until, block login/actions). Funcionamiento: GET /admin/reports, PATCH for actions with logs inmutables (insert audit\_log). Edge: Ban permanente – delete user if severe (cascade delete tiles). Criterio: Test auth (no access non-admin); logs verifiable.

1. GHOST MODE (VERSIÓN FINAL DEFINITIVA COMPLETA)

RF-33: Ghost Mode – Entorno Simulado Avanzado

Acceso:

Ruta: /admin/ghost-mode

Rol: Solo administrador.

Autenticación reforzada (ej. 2FA).

UI COMPLETA

Sidebar izquierda (320px ancho)

Título: "Ghost Mode – Simulador de Marketing".

Botón verde: "Crear Nuevo Fantasma".

Lista scrollable de usuarios fantasma con: Avatar 48px, Username, Fecha de creación, Botón "Poseer", Botón "Eliminar".

Filtro de búsqueda de fantasmas.

Botón rojo: "Limpiar Sesión Actual".

Área central:

Mapa 10×10 idéntico al real.

Barra superior: "Modo Simulado Activo – Actuando como @username".

Botón flotante rojo: "Iniciar Modo Grabación".

Inicialización del mapa simulado

Al entrar al modo, el mapa se genera con:

100 casillas ocupadas.

50 usuarios normales (ficticios).

25 usuarios VIP (ficticios, con borde dorado).

Valor inicial de casillas entre 10–50 Coins (aleatorio).

Racha entre 0–30 días aleatoria.

Imagen placeholder o generada por IA.

Ninguna casilla libre.

Una casilla solo se libera si hay abandono manual o mantenimiento simulado.

Crear Usuario Fantasma

Modal con los siguientes campos:

Username libre (sin validación de unicidad contra la DB real).

Avatar drag & drop 300×300. Soporta JPG, PNG, GIF, WebP. Max 5MB. Preview circular.

Opción VIP (activa borde dorado).

Botones Cancelar / Crear y Poseer Ahora.

Al crear:

Se inserta en ghost\_users en un esquema separado.

ID único en el ámbito simulado.

Saldo inicial: 10,000 Coins simulados.

El mapa se recarga con el nuevo fantasma como usuario activo.

Poseer Fantasma

Al hacer clic en "Poseer", el contexto del admin cambia.

Todas las acciones (ataques, defensas, compras) afectan al mundo simulado como si fueran ese usuario.

Las partículas, sonidos, timers y notificaciones funcionan igual que en el mundo real, pero son simuladas.

Indicador permanente en la esquina superior muestra a quién se está "poseyendo".

Modo Grabación

Al hacer clic en "Iniciar Modo Grabación":

Se oculta la sidebar izquierda.

Se oculta la barra superior con el indicador de modo.

Se ocultan todos los elementos de la interfaz de admin.

El mapa se maximiza al 100% del viewport.

NO se muestra ningún watermark.

NO se oculta el cursor del usuario.

Se utiliza la API MediaRecorder para capturar la pantalla/pestaña.

Resolución configurable: 1080p o 4K.

Opción de formato vertical 9:16.

Al finalizar la grabación:

Descarga automática del archivo .mp4 o .webm.

Opción para guardar la sesión de grabación (configuración de UI y acciones).

Exportar como Video

Al finalizar, se ofrecen opciones de duración: 15s / 30s / 60s / custom.

Calidad: 1080p / 4K.

Sin watermark.

Formato listo para TikTok/Reels.

Aislamiento Técnico

Se utiliza un esquema de PostgreSQL separado para todos los datos simulados: ghost\_users, ghost\_tiles, ghost\_transactions.

Nunca afecta la base de datos de producción.

Reset automático de la sesión simulada al salir del modo.

Logs separados para acciones en Ghost Mode.

Criterios de aceptación

Crear un fantasma en menos de 8 segundos.

El mapa se inicia siempre lleno.

Las casillas solo se liberan por abandono manual o mantenimiento.

La grabación es 100% idéntica a la experiencia real.

El video exportado está listo para su uso en redes sociales.

Reset con un clic, sin afectar producción.

1. MODO TIMELAPSE (VERSIÓN MEJORADA)

RF-34: Modo Timelapse – Visualización Histórica Avanzada

Acceso:

Desde la Navbar principal, un nuevo enlace: "Historia del Territorio".

Funcionalidad base:

Un slider temporal que permite al usuario desplazarse hacia atrás y adelante en el tiempo.

Al mover el slider, el mapa se re-renderiza para mostrar el estado exacto de cada casilla en el timestamp seleccionado.

Controles de velocidad (cámara rápida):

Botones de reproducción: Play, Pausa, y selector de velocidad (1x, 2x, 4x, 8x, etc.).

Al presionar Play, el mapa avanza en el tiempo a la velocidad seleccionada, actualizándose suavemente (por ejemplo, cada 100ms se avanza un intervalo proporcional).

La reproducción puede detenerse en cualquier momento y luego continuar o moverse manualmente con el slider.

Selector de fecha y hora exacta:

Un campo de entrada de datetime (calendario + hora) que permite al usuario saltar directamente a un instante específico.

Al seleccionar una fecha/hora, el slider se posiciona en ese punto y el mapa se actualiza.

Modal Histórico:

Al hacer clic en una casilla durante el modo Timelapse, se abre un modal con la información de ese instante histórico:

Imagen que tenía la casilla en ese momento.

Dueño.

Precio Real.

Racha.

Mensaje.

Enlaces.

Una mini-timeline lateral dentro del modal permite navegar por los cambios específicos de esa casilla (lista de eventos con timestamp).

Almacenamiento y eficiencia:

En lugar de snapshots periódicos, se utiliza una tabla de eventos (tile\_history) que registra cada cambio en cualquier casilla:

Creación/modificación de imagen, mensaje, enlaces.

Cambio de dueño (con puja asociada).

Activación/desactivación de escudo o defensa.

Inicio/fin de ataque.

Mantenimiento (cuando se abandona una casilla).

Cada evento contiene: tile\_id, timestamp, tipo de evento, y un snapshot completo del estado en ese momento (en JSONB) o los campos modificados (para reconstrucción eficiente).

La reproducción del timelapse se realiza consultando los eventos entre dos timestamps y reconstruyendo el estado en tiempo real en el frontend (con interpolación si es necesario).

Índices en (tile\_id, timestamp) y particionamiento por rango de fechas para consultas rápidas.

Exportación:

Un botón "Exportar Timelapse" permite generar un GIF o Video de duración configurable (15s / 30s / 60s / custom) que muestra la evolución del mapa (o de una casilla seleccionada) en el rango de tiempo elegido, a la velocidad seleccionada.

El renderizado puede ser client-side (para GIFs cortos) o server-side (usando FFmpeg) para videos más largos.

Performance:

Los eventos se cachean en Redis para consultas frecuentes.

La reconstrucción del estado para un timestamp dado se optimiza mediante la última instantánea previa más los eventos posteriores.

Criterios de aceptación:

El usuario puede reproducir el timelapse a diferentes velocidades sin saltos ni pérdida de detalle.

Saltar a una fecha/hora exacta muestra el estado correcto en menos de 1 segundo.

La exportación genera un video fluido con los cambios visibles.

La tabla de eventos no impacta el rendimiento de las operaciones en vivo (escritura asíncrona o en segundo plano).

1. WEB PUSH NOTIFICATIONS (NUEVO COMPLETO)

RF-35: Implementación de Notificaciones Push en el Navegador

Implementación:

Uso de la Web Push API estándar.

Instalación de un Service Worker que escuche y muestre las notificaciones incluso cuando la aplicación está en segundo plano (pero el navegador abierto).

Generación de claves VAPID para la comunicación segura entre el servidor y los navegadores.

Solicitud de permiso explícito al usuario durante el flujo de registro o en la primera interacción que lo requiera.

Eventos que disparan una notificación push:

Nueva puja más alta: Cuando un usuario es superado en un ataque que inició.

Defensa superada: Cuando la defensa preparada de un usuario falla porque la oferta superó su colchón, requiriendo acción manual.

Ataque iniciado: Cuando la casilla de un usuario es atacada por primera vez.

Escudo expirando: Una hora antes de que el escudo de una casilla se desactive.

Mantenimiento pendiente: Un recordatorio 24 horas antes del cobro de mantenimiento (quincenal).

1. Modo Oscuro (NUEVO – RF-36)

RF-36: Tema visual por usuario (modo claro / modo oscuro). Funcionamiento: El usuario puede alternar entre modo claro y modo oscuro mediante un interruptor visible en el header o en su perfil; la preferencia se persiste en \`users.preferences.dark_mode\` (backend) o \`localStorage\` (MVP) y se aplica a toda la interfaz. Si no hay preferencia guardada, se usa \`prefers-color-scheme\` del sistema. Paletas definidas en Propuesta de Diseño Frontend (docs/PROPUESTA_DISEÑO_FRONTEND.md). Prioridad: Media. Criterio: Transición suave al cambiar tema; contraste WCAG AA en ambos modos.

1. Requisitos No Funcionales

Rendimiento: Latencia <500 ms en acciones críticas (pujas, triggers defensas); soporte inicial para 5.000 usuarios concurrentes (test load with JMeter).

Escalabilidad: Arquitectura microservicios-ready con AWS Auto Scaling; horizontal scale for DB reads (réplicas RDS).

Seguridad: HTTPS obligatorio with certificados AWS; anti-SQL (prepared statements PostgreSQL), anti-XSS (escape in Next.js), anti-CSRF (tokens in forms/pujas); rate limiting 10 ataques/h por user (Redis cache).

Disponibilidad: Uptime >99.5% (AWS ELB for load balancing, multi-AZ for redundancia).

Usabilidad: Interfaz responsive (Next.js breakpoints); soporte WCAG 2.1 nivel AA (alt text in imágenes, keyboard nav in mapa/modals, disable titilación in prefs).

Calidad Atributos: Mantenibilidad (código modular with comments); Portabilidad (cloud-agnóstico futuro via env vars); Testabilidad (>80% coverage with Jest for frontend, Mocha for backend).

1. Requisitos de Interfaces Externas

Interfaces de Usuario: UI basada en Next.js: Mapa canvas-based for interactive grid, modals with React Portal for overlay, notificaciones via Toastify (auto-dismiss 5s), titilación CSS keyframes (define @keyframes blink {0% {opacity:1} 50% {opacity:0.5}}). [NUEVO] Sidebar y UI específica para /admin/ghost-mode. [NUEVO] Slider, controles de velocidad y selector de fecha en /historia.

Interfaces Software: API RESTful (ej. POST /api/tiles/{id}/attack {puja: int} – validate, process multi); WebSockets (Socket.io for 'tile\_update' events like new puja or trigger defensa).

Interfaces Comunicaciones: HTTPS; email via AWS SES (templates for "Ataque iniciado", "Defensa superada – repuja"); PayPal webhooks for async. [NUEVO] Web Push API (protocolo HTTP/2) para notificaciones push.

Interfaces Hardware: Ninguna específica (web-only, but optimize for mobile touch in zoom/pan).

1. Otros Requisitos

Requisitos Legales: Cumplir GDPR (consentimiento explícito for emails/notificaciones in registro, y para Web Push); no gambling (Coins no retirable, quema explicada in terms as game mechanic).

Internacionalización: Soporte UTC for timers/rachas (avoid local time issues); currencies in PayPal (USD inicial, expandable a EUR según disponibilidad); i18n in Next.js for es/en (strings like "Defensa preparada: Sí").

Requisitos de Reuso: Componentes reutilizables in Next.js (ej. <ModalTile details={...} /> for casilla views; <Countdown timer={end} /> for 24h/escudos).

1. Suposiciones, Dependencias y Restricciones

Suposiciones: Usuarios aceptan redondeo hacia arriba as fair play (documented in FAQs to avoid disputes); colchón in defensas no revelado publicly to preserve strategy (DB encryption if sensitive); titilación motiva defensa without overwhelming UI (A/B test in MVP for adjustment); multiple atacantes increase excitement and quema without overload server (monitor load in production).

Dependencias: Disponibilidad de PayPal for payments (fallback message error if downtime, with manual retry API); AWS uptime for crons/timers (use redundant zones); email service (AWS SES) for critical notifications like "Defensa superada – acción requerida within remaining hours". [NUEVO] Soporte del navegador para Web Push API y Service Workers.

Restricciones: Presupuesto MVP de referencia 50k USD (focus on core like defensas for high quema); time desarrollo 3 months (priorize RF Alta like multi-pujas); no custom hardware, all cloud-based.

1. Apéndices
   1. Glosario

Quema: Eliminación permanente de Coins (anti-inflación), calculada with redondeo up and logged (ej. 50% puja superada = insert log with amount, reason "Superado in ataque").

Puja: Oferta in Coins during ataque/defensa, validated > min and saldo sufficient; multi-pujas chain with immediate quema/devuelta on supersede.

Redondeo Estándar: Hacia arriba al entero (math.ceil), applied in all % (costs defensas, quema, +10% valor) to keep Coins integers; ex. 200.5=10 exact, but 210.5=10.5→11.

Colchón: Monto fijo deposited in defensa preparada for auto-puja; debited upfront, used in trigger check (if oferta <= precio\_real + colchón, auto-win).

Precio Real: Último valor transaccional (compra 10 o última puja exitosa +10% redondeo), mostrado públicamente en casilla/modal. Es la base para el cálculo del mantenimiento quincenal.

Titilación: Animación CSS for urgency in attacked tiles, loop until resolve; not in simulado only – real feature.

[NUEVO] Ghost Mode: Entorno de simulación aislado para fines de marketing y demostración.

[NUEVO] Timelapse: Función para visualizar la evolución histórica del mapa con control de velocidad y salto a fecha/hora exacta.

[NUEVO] Web Push: Notificaciones push del navegador basadas en eventos del juego.

1. Modelos de Análisis

Diagrama Entidad-Relación (ERD Textual): Users 1:N Tiles (owner\_id FK); Tiles 1:N Transactions (pujas, quema); Shields 1:1 Tiles (escudo\_end timestamp); Defensas 1:1 Tiles (tipo enum, colchón int, trigger\_time interval). [NUEVO] Esquemas separados ghost\_\* que replican la estructura pero están aislados. [NUEVO] Tabla tile\_history para eventos de timelapse (tile\_id, timestamp, event\_type, snapshot JSONB).

Diagrama de Estado para Defensa Preparada: Idle → Configurada (débito % + colchón) → Ataque Iniciado → Waiting Trigger (tiempo) → Check Oferta vs (precio + colchón) → If <=: Executed Auto (éxito, 50% oferta to defensor) → Success; If >: Cancel Auto, Notify Repuja → Manual Mode or Fail.

Diagrama de Secuencia for Ataque Multi: User1: Puja → System: Débito, Start Timer, Notify Dueño; User2: Puja > Max → System: Update Max, Quema/Devuelve 50/50 User1, Notify User1; Dueño: Config Defensa → System: Trigger After Time, Resolve vs Max.

1. Lista To-Be-Determined (TBD)

Costos exactos % defensas (refine post-MVP based on quema data).

Integración push notifications (Web Push API definida, pendiente de pruebas de compatibilidad con Safari y navegadores móviles).

AI moderación avanzada for imágenes (post-MVP if basic regex insufficient).

[NUEVO] Definir la granularidad de la tabla de eventos para timelapse (¿registrar cada cambio individual o solo cambios de estado relevantes? Se opta por cada cambio para no perder detalle).

[NUEVO] Frecuencia óptima de limpieza de eventos antiguos (política de retención de datos).

