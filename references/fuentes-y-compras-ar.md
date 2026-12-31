# Fuentes regionales, herramientas por rubro, compras y costos reales (AR)

Guía de recursos locales (digitales y de múltiples rubros) para resolver barato, comparar precios reales y no recomendar cosas imposibles o carísimas en Argentina. **No hardcodear precios ni alícuotas**: verificar en la fuente antes de cerrar un presupuesto y marcar lo no verificado en la sesión como `[ESTIMADO - VERIFICAR]`.

---

## 1. Web, dominios, hosting y stack digital

| Recurso | Para qué sirve en AR | Criterio práctico / qué elegir / límites freemium | URL |
| --- | --- | --- | --- |
| **NIC Argentina** | Comprar y renovar dominios `.com.ar` en pesos, rápido y barato. | Mejor punto de partida que un `.com` en USD si el público es argentino. Se gestiona con Clave Fiscal / TAD. | https://nic.ar/ |
| **Cloudflare** | Asociar DNS (incluyendo `.com.ar`), SSL, caché, proxy y protección básica gratis. | Plan gratis sin límite de tráfico estándar para DNS/proxy; excelente para abaratar hosting y acelerar sitios. (Otros productos como Workers/R2/Pages tienen cuotas free generosas `[ESTIMADO - VERIFICAR]`.) | https://www.cloudflare.com/ |
| **DonWeb** | Hosting nacional en pesos, rápido para Argentina y sin impuestos complicados por pago en USD. | **Aconsejar según el caso:** *Web Hosting compartido* para webs simples/WordPress/PHP y mails básicos; *VPS / Cloud Server* si necesitás Node/Python/Docker, Postgres propio, bots o control root (suele rendir mucho más que pagar SaaS en USD); *Correo corporativo* solo si no querés montar mail en el hosting. | https://donweb.com/es-ar/ |
| **Neolo Argentina** | Hosting web nacional/regional en pesos. | Alternativa local a DonWeb para web hosting compartido, WordPress y dominios; comparar promo inicial vs. precio de renovación `[ESTIMADO - VERIFICAR]`. | https://www.neolo.com/argentina/ |
| **BaeHost** | Hosting web y VPS en Argentina. | Otra alternativa nacional fuerte para comparar planes de web hosting, VPS o servidores dedicados locales sin pagar impuestos de tarjeta en USD. | https://baehost.com/ |
| **Empretienda** | Crear una tienda online súper barata. | Muy buena opción `Tier 0 / 1` para emprendedores en AR que quieren vender rápido con bajo costo fijo mensual antes de gastar en desarrollo a medida. | https://www.empretienda.com/ |
| **Tiendanube** | Crear tiendas online rápidas con ecosistema grande de integraciones AR. | Más completa y con más apps/integraciones que Empretienda, pero revisar costo fijo + posibles comisiones por transacción según plan/medio de pago `[ESTIMADO - VERIFICAR]`. | https://www.tiendanube.com/ |
| **Can I Vibe Code It** | Encontrar alternativas gratis o armables en PC para ahorrarse suscripciones SaaS. | Clave para la mentalidad `Tier -1 / 0`: antes de pagar un SaaS mensual en USD, chequear si existe una herramienta open source local o si se resuelve con un script/app simple en tu PC. | https://canivibecodeit.com/ |
| **GitHub** | Guardar proyectos, versionar código, backups chicos y publicar sitios estáticos (GitHub Pages). | No es nacional pero es indispensable. Límite práctico de **100 MB por archivo** en Git estándar (evitar subir videos/backups pesados; usar `.gitignore` o storage aparte). | https://github.com/ |
| **Supabase** | Base de datos PostgreSQL + Auth + Storage gratis para arrancar rápido sin configurar servidor. | **Plan gratis (freemium)** `[ESTIMADO - VERIFICAR límites vigentes]`: ~500 MB de DB, ~5 GB de ancho de banda (egress), ~1 GB de storage para imágenes/archivos y **pausa por inactividad** en proyectos free sin tráfico. **Criterio AR:** ideal para MVP/prototipo exprimiendo el free tier (comprimir imágenes, guardar media pesada afuera, no guardar blobs en DB). **El plan pago en USD no suele ser muy buena relación calidad-precio**: cuando queda corto, suele convenir migrar a un VPS económico (ej. DonWeb) con PostgreSQL propio antes que pagar el salto en dólares. | https://supabase.com/ |

---

## 2. Comparadores de precios, consumo y compras generales

| Recurso | Rubro | Uso práctico en AR | URL |
| --- | --- | --- | --- |
| **ComparaYa** | Comparador general | Comparar precios de productos entre tiendas para encontrar el más barato antes de comprar. | https://comparaya.net/ |
| **Precialo** | Comparador general | Segundo comparador rápido de precios de productos en tiendas argentinas para cruzar resultados. | https://precialo.com.ar/ |
| **SoloPrecio** | Comparador general | Otro comparador local de precios de productos para validar piso real de mercado. | https://soloprecio.com.ar/ |
| **Historial de Precios** | Seguimiento / historial | Ver el historial de precios de un producto antes de comprar (ideal en AR para detectar "ofertas" infladas en Hot Sale / CyberMonday). | https://historial.com.ar/ |
| **Ratoneando** | Supermercados | Comparar precios de productos de supermercado en Argentina para gastar lo menos posible en compras diarias o insumos. | https://ratoneando.ar/ |
| **Precios Claros** | Supermercados / consumo masivo | Comparador oficial de precios de productos de supermercado por zona/sucursal. | https://www.preciosclaros.gob.ar/ |
| **Elegí Mejor** | Salud / farmacias | Comparar precios de medicamentos y fármacos entre farmacias en Argentina (gran ahorro en tratamientos continuos o compras recurrentes). | https://www.elegimejor.com.ar/ |
| **Mercado Libre Argentina** | Marketplace general | La vieja confiable para comprar casi cualquier cosa y tomar referencia de stock local real y envío. Comparar siempre si conviene pedir factura A/B o buscar al vendedor directo por fuera para ahorrar comisión. | https://www.mercadolibre.com.ar/ |
| **Coto Digital / Carrefour** | Supermercados / insumos diarios | Referencia rápida de precios minoristas, promos bancarias/billeteras y stock para compras de oficina, local o casa. | https://www.cotodigital.com.ar/ · https://www.carrefour.com.ar/ |

---

## 3. Hardware, PC, electrónica, ferretería y construcción

| Recurso | Rubro | Uso práctico en AR | URL |
| --- | --- | --- | --- |
| **HardGamers** | Hardware / PC | Comparador de precios entre decenas de tiendas argentinas de componentes de PC (evita pagar de más en Mercado Libre). | https://www.hardgamers.com.ar/ |
| **Compra Gamer** | Hardware / PC | Tienda local de referencia para componentes de PC, armado y precio testigo. | https://www.compragamer.com/ |
| **Electrocomponentes** | Electrónica / instrumental | Componentes electrónicos, fuentes, cables, herramientas y repuestos técnicos con stock local. | https://electrocomponentes.com/ |
| **Easy / Sodimac** | Ferretería / construcción / hogar | Referencia rápida de precios y stock para materiales, herramientas, electricidad y plomería. *Tip AR:* usarlos como techo de precio y cotizar igual en ferretería de barrio o corralón local (en materiales pesados suele haber mucha diferencia). | https://www.easy.com.ar/ · https://www.sodimac.com.ar/ |

*(Además, para insumos por volumen o repuestos específicos, priorizar distribuidores locales o zonas mayoristas —ej. Once, Warnes, casas de electrónica/ferreterías industriales del interior— antes que marketplace o importación.)*

---

## 4. Finanzas, pagos, impuestos e inversiones

| Recurso | Rubro | Uso práctico en AR | URL |
| --- | --- | --- | --- |
| **Mercado Pago** | Billetera virtual / cobros | Billetera principal del país para cobros QR/link, transferencias, pago de servicios y liquidez diaria. Vigilar comisiones + IVA sobre comisión y retenciones IIBB. | https://www.mercadopago.com.ar/ |
| **Portfolio Personal Inversiones (PPI)** | Inversiones / bolsa | Broker local para comprar y gestionar acciones, CEDEARs, bonos, dólar MEP y FCI. | https://www.portfoliopersonal.com/ |
| **ComparaTasas** | Tasas y rendimientos | Comparar en un vistazo tasas de billeteras virtuales, cuentas remuneradas, plazos fijos y FCI para no dejar pesos quietos perdiendo contra inflación. | https://comparatasas.ar/ |
| **CriptoYa** | Cripto / dólar cripto | Comparar cotizaciones reales de USDT/USDC/BTC y dólar cripto entre exchanges que operan en Argentina (útil para cobrar del exterior o comparar contra MEP). | https://criptoya.com/ |
| **Impuestito** | Servicios digitales / dólar tarjeta | Calcular el costo final real en pesos (con impuestos/percepciones) de suscripciones en USD (hosting afuera, SaaS, juegos, licencias). | https://impuestito.org/ |
| **Dólar Hoy** | Cotizaciones de dólar | Consulta visual rápida de cotizaciones (oficial, blue, MEP, CCL, cripto, tarjeta) para referencias rápidas del día. | https://dolarhoy.com/ |
| **BCRA API / DolarApi** | Tipos de cambio (API) | `api.bcra.gob.ar` para tipo de cambio oficial/contable y `dolarapi.com` para referencia rápida vía API (oficial, MEP, CCL, blue, mayorista). | https://api.bcra.gob.ar/ · https://dolarapi.com/ |

---

## 5. Trámites, Estado, clima, automotor e inmuebles

| Recurso | Rubro | Uso práctico en AR | URL |
| --- | --- | --- | --- |
| **ARCA (ex AFIP)** | Trámites fiscales | Monotributo, facturación electrónica, constancias, clave fiscal, puntos de venta y resoluciones. | https://www.afip.gob.ar/landing/default.asp |
| **Argentina.gob.ar / Mi Argentina** | Trámites públicos y credenciales | Guía oficial de trámites nacionales, turnos, documentación digital y normativas. | https://www.argentina.gob.ar/ · https://mi.argentina.gob.ar/ |
| **Defensa del Consumidor** | Reclamos comerciales | Canal oficial para reclamos ante incumplimientos de garantía, bancos, servicios o compras online. | https://www.argentina.gob.ar/defensadelconsumidor |
| **Boletín Oficial** | Normativa vigente | Confirmar decretos, leyes y resoluciones antes de dar por cierta una regla fiscal o regulatoria. | https://www.boletinoficial.gob.ar/ |
| **Servicio Meteorológico Nacional (SMN)** | Clima y alertas | Pronóstico oficial, alertas tempranas y datos climáticos (clave para agro, logística, obras, eventos y automatizaciones). | https://www.smn.gob.ar/ |
| **DNRPA** | Automotor / vehículos | Trámites del automotor, radicación, turnos y tablas de valuación de vehículos. | https://www.dnrpa.gov.ar/ |
| **Zonaprop / Argenprop** | Inmuebles / alquileres | Referencia de mercado para alquileres comerciales/vivienda, locales, depósitos y tasaciones. | https://www.zonaprop.com.ar/ · https://www.argenprop.com/ |
| **Rentas provinciales (IIBB)** | Impuestos provinciales | AGIP (CABA), ARBA (PBA), API (Santa Fe), Rentas Córdoba, etc. Consultar el portal de la jurisdicción aplicable `[PENDIENTE DE VERIFICAR URLs provinciales específicas]`. | Según provincia |

---

## 6. Política de compras y hardware (orden de prioridad)

Seguir estrictamente este orden al proponer equipamiento, repuestos o infraestructura física:

1. **Inventario existente (`Tier -1`):** PC/notebook vieja, router en desuso, celular Android viejo (cámara, servidor local, lector QR o terminal), cables, fuentes ATX/USB sobrantes, cajas estancas recicladas.
2. **Stock local barato / industria nacional / repuestos conseguibles:** cosas con stock hoy en Argentina (comparando en ComparaYa, HardGamers, distribuidor local o Mercado Libre) y repuestos estándar.
3. **Alternativas genéricas / chinas accesibles con stock en AR:** clones de placas/sensores, fuentes switching genéricas bien dimensionadas (con margen de corriente), routers/switches económicos, cámaras IP compatibles RTSP/ONVIF.
4. **Importado de marca / courier / aduana:** **solo** cuando el usuario rechazó las anteriores o existe un bloqueo duro real (seguridad eléctrica certificada, precisión metrológica, garantía crítica o inexistencia local).

---

## 7. Desglose obligatorio de costos reales

Nunca tirar un solo "cuesta \$X" o "sale USD 10". Separar los componentes que apliquen:

| Concepto | Qué vigilar en Argentina |
| --- | --- |
| **Costo base / por uso** | Precio unitario, suscripción mensual o tarifa por operación (aclarar moneda y tipo de cambio usado; usar Impuestito si se paga en USD con tarjeta local). |
| **Impuestos sobre comisiones** | En pasarelas y marketplaces suele aplicarse **IVA (21% habitual `[ESTIMADO - VERIFICAR]`) sobre la comisión**, no solo la comisión nominal. |
| **Retenciones / percepciones** | IIBB (SIRCREB/SIRCUPA o padrones provinciales), Ganancias e IVA según condición fiscal (Monotributo vs. RI vs. exento). Afectan el **flujo de caja** real. |
| **Financiación / plazo de acreditación** | Cuotas "sin interés" o acreditación inmediata suelen sumar costo financiero alto. |
| **Envío / aduana / courier** | Flete local, embalaje, derechos/tasas/honorarios de despachante si viene de afuera. |
| **Mantenimiento y operativos** | Renovación de certificados digitales (ARCA), hosting/VPS, energía, repuestos, horas de soporte o carga manual. |

---

## 8. Checklist rápido de realidad local

- ¿Funciona sin tarjeta internacional ni cuenta en EE. UU.?
- Si es freemium, ¿se puede estirar el plan gratis antes de pagar o conviene un hosting/VPS nacional?
- ¿Qué pasa si se corta internet o la luz unas horas?
- ¿Existe repuesto local si se quema mañana?
- ¿Quién lo mantiene dentro de 6 meses si el que lo armó no está?
