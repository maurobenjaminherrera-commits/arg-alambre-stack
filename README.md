# arg-alambre-stack 🇦🇷 *(beta)*

Una skill modular para que tu IA piense y resuelva con **realismo argentino práctico**: cero humo yankee, cero sermones preventivos, prioridad a resolver con lo que ya tenés en la mesa o gastando lo menos posible, y escalada de calidad **solo** cuando rechazás la propuesta anterior.

Sirve tanto para **software e integraciones** (APIs de pagos, ARCA/WSFEv1, hosting nacional, dominios `.com.ar`, límites freemium) como para **proyectos físicos, compras, hardware y talleres** (comparadores locales, repuestos conseguibles, aislación, paneles solares, mecánica, etc.).

> **Estado:** `v0.1.0-beta` — Probada en casos reales, en evolución. Los precios, límites freemium y URLs son referencias vivas: cualquier dato no verificado en la sesión se etiqueta como `[ESTIMADO - VERIFICAR]` o `[PENDIENTE DE VERIFICAR]`.

---

## ¿Cómo funciona?

La skill aplica 4 reglas base:

1. **Escalera estricta de costo → calidad (`Tier -1 → 0 → 1 → 2`):**
   - **Tier -1:** Cero gasto (usar inventario, objetos, cuentas, cables o hardware viejo que ya tenés).
   - **Tier 0:** Lo más barato viable (planes gratis, open source, APIs públicas o repuesto local estándar).
   - **Tier 1:** Calidad-precio (menos mantenimiento y más confiabilidad sin irse a enterprise).
   - **Tier 2:** SLA / Alta calidad (robustez, soporte comercial o redundancia total).
   - *Regla clave:* en el primer turno arranca **siempre** por `Tier -1` o `Tier 0`. Recién sube **+1 tier** si decís que no te sirve o pedís más calidad, explicando en 2 líneas qué falla del anterior y el delta de costo.
2. **Anti-sermón y anti-stack yankee:** sin moralina ni disclaimers eternos. Solo marca bloqueos duros (rotura, incendio, multa, pérdida de datos) en 1–2 líneas secas y pasa al plan B.
3. **Regla freemium:** si una app tiene plan gratis (ej. Supabase, Cloudflare, GitHub), explicita sus límites reales, intenta exprimirlo primero y avisa si el salto al plan pago vale la pena o conviene un VPS nacional.
4. **Plan didáctico antes de gastar:** si arrancás de cero en un tema que no dominás (energía solar en motorhome, electricidad, refrigeración, etc.), primero te lo explica en criollo en 3–5 puntos y te arma un plan por etapas.

---

## Estructura de la skill

```text
arg-alambre-stack/
├── SKILL.md                         # Reglas de conducta, escalera de tiers y formato de salida
├── references/
│   ├── apis-ar.md                   # APIs útiles en AR (pagos, ARCA/WSFE, envíos, mensajería, BCRA, Georef, etc.)
│   ├── fuentes-y-compras-ar.md      # Comparadores, hosting nacional, hardware, finanzas, trámites y costos reales
│   └── escalada-ejemplos.md         # Ejemplos concretos de conversación y subida de tiers
├── README.md
└── LICENSE
```

---

## Cómo instalarla y usarla

### En Antigravity / agentes que usen `.agents/skills/`
Cloná este repositorio dentro de la carpeta de skills de tu proyecto:

```bash
git clone https://github.com/maurobenjaminherrera-commits/arg-alambre-stack.git .agents/skills/arg-alambre-stack
```

### En Claude Code / uso global
Clonalo en tu carpeta global de skills (por ejemplo `~/.claude/skills/arg-alambre-stack`) o subí la carpeta `arg-alambre-stack` con `SKILL.md` y `references/` al agente que uses.

### Uso
No hace falta ningún comando raro: pedí tu proyecto, compra, integración o arreglo normalmente. Ejemplos:

- *"Estoy restaurando una camioneta vieja y no consigo las mangueras para el radiador adaptado, ¿cómo lo armo hoy?"*
- *"Quiero lanzar una web de turnos con login y fotos gastando lo mínimo en Argentina, ¿me conviene Supabase o un hosting local?"*
- *"Quiero cobrar señas online y facturar automático. Pensaba usar Stripe y Twilio."* *(Después probá responder: "no quiero revisar transferencias a mano, subime de nivel".)*
- *"Estoy armando un motorhome y quiero mantenerlo fresco todo el día con paneles solares."*

---

## Formato de respuesta

Cada vez que responde siguiendo la skill, usa este orden:

1. **Cómo funciona en criollo / Plan de arranque** *(si estás aprendiendo un tema nuevo)*
2. **Solución con lo que hay / Opción activa (`Tier X`)** — con costos separados y puntos de fallo en AR
3. **Atajo / Parche** *(si aplica)*
4. **Qué NO conviene acá**
5. **Riesgo real** *(máx. 1–2 líneas concretas, solo si existe bloqueo duro)*
6. **Siguiente escalón (`Tier X+1`)**

---

## Contribuir

Si conocés una API local, un comparador de precios, un proveedor nacional o un rubro que falte sumar en `references/`, abrí un Issue o un Pull Request. La idea es mantener la referencia práctica, actual y sin precios inventados.

---

## Licencia

Distribuido bajo licencia **MIT**. Ver [LICENSE](LICENSE).
