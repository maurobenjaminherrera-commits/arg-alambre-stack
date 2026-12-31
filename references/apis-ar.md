# Catálogo de APIs útiles en Argentina

Referencia viva de integraciones frecuentes en proyectos argentinos. **No incluye precios estáticos**: las comisiones, alícuotas y límites de free tier cambian seguido y deben verificarse en el sitio oficial antes de presupuestar. Cualquier dato numérico o tarifa no confirmada en la sesión debe marcarse como `[ESTIMADO - VERIFICAR]`.

---

## 1. Pagos y cobros

| Servicio | Caso de uso | Sandbox / Free tier | Costos ocultos y fricciones en AR | URL oficial |
| --- | --- | --- | --- | --- |
| **Mercado Pago (Checkout Pro / Checkout API / Bricks)** | Cobros online, QR, links de pago, suscripciones, tarjetas y dinero en cuenta. | Sí, panel de Developers con credenciales de prueba (sin costo fijo de alta). | Comisión + **IVA sobre comisión** + costo de financiación/acreditación anticipada (cuotas o acreditación inmediata). Retenciones/percepciones de IIBB/Ganancias según condición fiscal y jurisdicción. Contracargos. | https://www.mercadopago.com.ar/developers |
| **Ualá Bis (API Cobros Online v2)** | Alternativa de cobro con acreditación en cuenta Ualá, webhooks, devoluciones totales. | Consultar documentación de test en el portal. | Comisión + IVA sobre comisión; retenciones según situación fiscal; verificar si soporta todos los flujos de tu negocio (ej. split o suscripciones complejas). | https://developers.ualabis.com.ar/ |
| **Mobbex** | Multiadquirencia, split de pagos (marketplaces), suscripciones y promociones. | Sí, sandbox disponible. | Costos de plataforma + costos del adquirente + IVA sobre comisiones. Alta comercial y tiempos de onboarding según rubro. | https://mobbex.dev/ |
| **Payway (ex Decidir / Prisma)** | Procesamiento directo de tarjetas para comercios medianos/grandes o con cuenta bancaria corporativa. | Ambiente de testing disponible con alta. | Contrato comercial, costos por adquirencia/PCI y tiempos de acreditación tradicionales de tarjetas. | `[PENDIENTE DE VERIFICAR]` (buscar portal oficial vigente de Payway Developers / Decidir) |
| **Transferencia directa (CVU/CBU + Alias)** *(Tier -1)* | Cobro sin comisión de pasarela para tickets medianos/grandes o bajo volumen. | Gratis (solo cuenta bancaria/billetera ya abierta). | Conciliación manual (comprobante por WhatsApp) salvo que integres lectura de movimientos/webhooks de tu banco o PSP. Riesgo de comprobantes truchos: acreditar recién cuando entra el dinero en la cuenta. | N/A |

**Nota anti-yankee:** Stripe no opera de forma nativa para empresas locales facturando en ARS sin estructura en el exterior. Si un cliente pide cobrar en USD desde afuera, evaluar fricción bancaria, comisiones de conversión, factura E y costos de mantenimiento antes de proponer Stripe/PayPal.

---

## 2. Facturación electrónica (ARCA / ex AFIP)

| Servicio | Caso de uso | Sandbox / Free tier | Costos ocultos y fricciones en AR | URL oficial |
| --- | --- | --- | --- | --- |
| **ARCA WSAA + WSFEv1 (directo SOAP)** | Emisión automática de factura electrónica (CAE) desde sistema propio. | Sí, entorno de homologación gratuito (WSASS + `wswhomo`). | Sin costo de API, pero exige certificado digital X.509 (renovable periódicamente), caché de Ticket de Acceso (TA ~12 h), alta de punto de venta RECE y mantenimiento ante cambios de RG (ej. XML/SOAP, alícuotas, leyendas). | https://www.afip.gob.ar/ws/ |
| **ARCA Comprobantes en Línea** *(Tier -1)* | Emisión manual gratuita para bajo volumen. | Gratis con Clave Fiscal. | Tiempo operativo manual. No escala bien arriba de decenas de comprobantes diarios. | https://www.afip.gob.ar/ (acceso con Clave Fiscal) |
| **Wrappers / SDKs de terceros (ej. AfipSDK u otros)** | Evitar pelear con SOAP, OpenSSL y firma de CMS en WSAA. | Suelen tener tier gratuito limitado o prueba `[ESTIMADO - VERIFICAR]`. | Suscripción mensual o costo por comprobante cuando superás el tier gratis; dependencia de un tercero y manejo sensible de certificado/clave privada. | https://afipsdk.com/ *(revisar términos y planes vigentes)* |

**WSDL de referencia WSFEv1:**
- Homologación: `https://wswhomo.afip.gov.ar/wsfev1/service.asmx?WSDL`
- Producción: `https://servicios1.afip.gov.ar/wsfev1/service.asmx?WSDL`

---

## 3. Logística y envíos

| Servicio | Caso de uso | Sandbox / Free tier | Costos ocultos y fricciones en AR | URL oficial |
| --- | --- | --- | --- | --- |
| **Andreani Developers** | Cotización, pre-envíos, etiquetas y tracking. | Sí, entorno QA/Sandbox (requiere cuenta/alta comercial). | Token con expiración; tarifas varían por peso aforado/volumen y zona; costos de seguro y reintentos de entrega. | https://developers.andreani.com/ |
| **OCA Developers (e-Pak)** | Paquetería, retiro/admisión, etiquetas y tracking (REST y SOAP legado). | Requiere contrato comercial / cuenta activa e-Pak. | Mezcla de APIs REST y SOAP viejas; operativas asignadas manualmente por ejecutivo comercial. | https://developers.oca.com.ar/ |
| **Correo Argentino (MiCorreo / Paq.Ar)** | Máxima capilaridad nacional (llega donde otros no). | Alta comercial / validación previa. | Burocracia y demoras en entrega de credenciales; cambios de documentación/endpoints. Pedir el alta apenas arranca el proyecto. | https://www.correoargentino.com.ar/ (sección integraciones / MiCorreo) |
| **Agregadores multi-carrier (Enviopack, Zipnova, etc.)** | Una sola API para varios correos y cotización comparativa. | Variable según proveedor `[ESTIMADO - VERIFICAR]`. | Fee por envío o mensualidad; margen oculto en tarifa vs. convenio directo cuando crece el volumen. | `[PENDIENTE DE VERIFICAR]` (confirmar URL oficial del agregador elegido) |
| **Mensajería local / motomensajería + planilla** *(Tier -1)* | Entregas en CABA/GBA o ciudad propia sin integrar correo. | Gratis (solo coordinación). | No tiene tracking automático ni cobertura federal. | N/A |

---

## 4. Mensajería y notificaciones

| Servicio | Caso de uso | Sandbox / Free tier | Costos ocultos y fricciones en AR | URL oficial |
| --- | --- | --- | --- | --- |
| **WhatsApp Cloud API (Meta oficial)** | Automatización oficial, bots, notificaciones de pedido y códigos OTP. | Mensajes entrantes gratis y cupo mensual de mensajes de servicio gratis; ventana gratuita de 72 h desde anuncios Click-to-WhatsApp `[ESTIMADO - VERIFICAR cambios de política de Meta]`. | Costo en **USD** por mensaje de plantilla (marketing / utilidad / autenticación) + impuestos al pago en moneda extranjera si se paga con tarjeta local. Aprobación de plantillas y verificación de negocio en Meta Business. | https://developers.facebook.com/docs/whatsapp/cloud-api/ `[PENDIENTE DE VERIFICAR ruta exacta si Meta la mueve]` |
| **Email transaccional / SMTP propio o free tier** | Confirmaciones, facturas PDF, avisos donde WhatsApp no es obligatorio. | Free tiers generosos o SMTP del hosting ya contratado. | Entregabilidad (SPF/DKIM/DMARC); en AR el cliente responde mucho más rápido por WhatsApp que por mail. | Depende del proveedor |
| **Gateways no oficiales de WhatsApp (ej. Evolution API / Baileys)** *(Atajo / Tier 0)* | Prototipos internos o bajo volumen sin pagar plantillas ni esperar aprobación de Meta. | Open source (solo cuesta el VPS o PC propia). | **Riesgo real de baneo del número** si se hace spam o alto volumen; se corta cuando WhatsApp actualiza el protocolo web. No usar en el número principal de la empresa sin backup. | `[PENDIENTE DE VERIFICAR]` |
| **Bot de Telegram** *(Tier 0)* | Alertas internas, monitoreo, dashboards rápidos para el dueño/equipo. | Totalmente gratis, sin verificación de negocio. | No sirve si el usuario final (cliente argentino promedio) exige WhatsApp. | https://core.telegram.org/bots/api `[PENDIENTE DE VERIFICAR]` |

**Nota anti-yankee:** Twilio SMS para Argentina suele ser caro y tener fricciones de entregabilidad/registro frente a WhatsApp o email. No proponer SMS como canal por defecto en AR sin justificar.

---

## 5. Validación fiscal, crediticia y datos públicos (KYC / utilidades)

| Servicio | Caso de uso | Sandbox / Free tier | Costos ocultos y fricciones en AR | URL oficial |
| --- | --- | --- | --- | --- |
| **BCRA — Central de Deudores** | Consultar deudas, situación crediticia y cheques rechazados por CUIT/CUIL/CDI. | Pública, gratuita y sin autenticación. | Solo informa datos reportados al sistema financiero (con rezago mensual); no reemplaza verificación de identidad biométrica. | https://api.bcra.gob.ar/ |
| **BCRA — Estadísticas Cambiarias** | Tipo de cambio oficial y cotizaciones de divisas. | Pública, gratuita y sin autenticación. | Solo cotización oficial / referencia del BCRA (no refleja paralelos ni financieras). | https://api.bcra.gob.ar/ |
| **ARCA — Padrón / Constancia de Inscripción (`ws_sr_constancia_inscripcion`)** | Validar CUIT, razón social, domicilio fiscal, impuestos y Monotributo/RI. | Homologación gratuita (`awshomo`). | Requiere certificado digital + WSAA y habilitar relación en Clave Fiscal. | https://www.afip.gob.ar/ws/ (y WSDL homologación `https://awshomo.arca.gob.ar/sr-padron/webservices/personaServiceA5?WSDL`) |
| **Georef (`datos.gob.ar`)** | Normalizar provincias, departamentos, localidades, calles y geocodificación. | Pública, gratuita, open source; permite descarga masiva CSV/JSON/GeoJSON. | Datos de calles/alturas pueden tener faltantes en zonas rurales o barrios nuevos. | https://apis.datos.gob.ar/georef/api/ |
| **DolarApi** | Consulta rápida en JSON de cotizaciones (oficial, blue, MEP, CCL, mayorista). | Pública, gratuita y sin API key. | Servicio comunitario/independiente (no oficial del BCRA): bueno para referencia/visualización, no como única fuente contable/normativa. | https://dolarapi.com/ |
| **CriptoYa API** | Cotizaciones de dólar cripto y exchanges argentinos en tiempo real. | Pública y gratuita. | Spreads varían por liquidez y horario; no es tipo de cambio oficial contable. | https://criptoya.com/ |
| **Servicio Meteorológico Nacional (SMN)** | Datos meteorológicos, pronósticos y alertas oficiales para agro, logística, obras o apps locales. | Datos públicos gratuitos (consultar endpoints/descargas oficiales). | Formatos y disponibilidad pueden cambiar; conviene cachear lecturas localmente. | https://www.smn.gob.ar/ |

---

## 6. E-commerce y marketplaces

| Servicio | Caso de uso | Sandbox / Free tier | Costos ocultos y fricciones en AR | URL oficial |
| --- | --- | --- | --- | --- |
| **Mercado Libre Developers** | Sincronizar publicaciones, stock, pedidos, preguntas y envíos (OAuth 2.0). | Gratis crear app en DevCenter (con cuentas de prueba). | Comisiones de venta + costos de envío según reputación/precio; cambios frecuentes de API; reglas estrictas de mensajería y reputación. | https://developers.mercadolibre.com/ |
| **Empretienda / Tiendanube / WooCommerce** | Evitar programar e-commerce desde cero cuando el foco es vender rápido. | WooCommerce open source (solo hosting); Empretienda es la opción más económica de entrada; Tiendanube tiene más apps/integraciones `[ESTIMADO - VERIFICAR planes]`. | Tiendanube cobra suscripción + posibles costos por transacción según plan/medio de pago; plugins de terceros en WooCommerce pueden romperse o requerir mantenimiento. | https://www.empretienda.com/ · https://www.tiendanube.com/ |
