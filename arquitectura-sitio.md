# Arquitectura de sitio — a13i-partner

Repo `axellaban/a13i`. Deploy `a13i-partner.vercel.app`. Rol: DFY + lead magnets.

## Rutas

```
/                → conversión A13i Partner: propuesta de valor + métricas de trayectoria + 5 casos reales (incluye Mindlin Developers) + método + test de encaje + aplicación + Calendly + bio al cierre (sesion.html)
/laboratorio     → réplica sincronizada en vivo de a13i-lab.vercel.app (laboratorio.html + proxy /lab-upstream + fallback laboratorio-snapshot.html)
/soluciones      → catálogo técnico de capacidades y formatos: 4 pilares del Sistema Operativo de IA + método en 4 fases + 3 formatos de trabajo (DFY 1:1, Fractional CAIO, Equity) + FAQs, redirigiendo a /#appForm (soluciones.html)
/trayectoria     → trayectoria verificable de Axel Laban Arzubi (HolaVeggie, Grupo Marquez, The Fresh Agency, FCE-UBA, eCommerce Institute, YouTube, A13i) (trayectoria.html)
/equity          → modelo de equity e incentivos alineados adaptado a A13i (Fractional CAIO + infraestructura core de IA + filtro de elegibilidad) (equity.html)
/tesis           → tesis de A13i: demo con IA vs. operar en producción, 5 fallas operativas, Dirección × Fuerza (Humo vs. Caos vs. Apalancamiento) y ecosistema Partner + Lab (tesis.html)
/thankyou        → post-agenda con los 5 casos reales y formulario (thankyou.html)
optin.html       → stub de redirect legacy, apunta cross-domain a a13i-accelerator.vercel.app/calculadora
/Jezabel/        → portfolio de Dalila Jezabel Arzubi (artista visual). Sitio independiente, sin relación con el funnel: sin Pixel/GA4, sin webhooks. Ver Jezabel/README.md
```

`/laboratorio` se mantiene siempre actualizado contra `https://a13i-lab.vercel.app/` mediante un proxy same-origin en `vercel.json` (`/lab-upstream` → `https://a13i-lab.vercel.app/`), evitando bloqueos de `X-Frame-Options: SAMEORIGIN` y CORS, con fallback automático a `raw.githubusercontent.com/axellaban/a13i-lab/HEAD/index.html` y a un snapshot local (`laboratorio-snapshot.html` + `assets/lab/`) para uso offline.

`/Jezabel/` es un sitio estático aparte (template "Portfolio for Creatives", GPL-3.0) que vive en su carpeta con sus propios `styles/`, `js/` e `includes/`. Usa rutas relativas, así que necesita la barra final: `Jezabel/index.html` redirige `/Jezabel` → `/Jezabel/` por JS. La ruta distingue mayúsculas: `/jezabel` en minúscula da 404. No mezclar sus assets con los de la raíz.

## Migración de lead magnets a `a13i-accelerator` (2026-07-06)

`/calculadora`, `/ops-canvas`, `/quick-wins-ai` y `wa-redirect.html` (+ assets `av-01..04.webp`) se movieron al repo `axellaban/a13i-accelerator` (deploy `a13i-accelerator.vercel.app`) para que el funnel real matchee lo documentado en `02-oferta.md`: contenido gratis → lead magnet → DWY (accelerator) → DFY (este repo). Efecto secundario: accelerator pasa a recibir tráfico externo real, lo cual contradice la nota de `05-decisiones.md` de que era "no público, sin tráfico apuntándole" — ese doc necesita actualizarse.

Links cross-repo después de la migración: `sesion.html` → calculadora vía `https://a13i-accelerator.vercel.app/calculadora`; `wa-redirect.html` (ahora en accelerator) → este repo vía `https://a13i-partner.vercel.app/`; `optin.html` (se queda acá por compatibilidad de links viejos) → redirige a la nueva URL de accelerator. `axel.jpg` y `og-image.jpg` quedaron duplicados en ambos repos (siguen usándose en `sesion.html`/`thankyou.html` acá, y en las páginas movidas allá).

## Estado del root (verificado en producción 2026-07-04)

Kicker de ICP arriba del H1 ("Implementación de IA para dueños de eCommerce con equipo operativo"), eyebrow `A13I · Sesión de Mapeo Operativo`, un solo CTA (sin barra superior), link a la calculadora dentro del bloque de aplicación con framing de preparación pre-llamada, anclaje de valor ("la sesión es la primera fase del programa y la hago yo directamente"), línea de capacidad sin promesa vaga ("cuatro operaciones por mes, es lo que permite estar adentro de cada una"), doble descalificación (por caso de uso y por perfil builder), title y metas orientados a "Implementación de IA para operaciones de eCommerce", root indexable (noindex solo en `/thankyou` y `wa-redirect`). Los casos se muestran con la regla de atribución de `02`.

## Lead magnet 3 — `/quick-wins-ai` (agregado 2026-07-05, corregido dos veces el mismo día)

El documento (32 iniciativas de IA para eCommerce en LATAM: 4 verticales × 4 áreas × quick win/big swing, con métrica de impacto, stack recomendado y riesgo principal) se entrega en **PDF, a mano, por WhatsApp**. Ese PDF lo arma Axel por su cuenta, fuera de este repo — no vive acá ni se genera con código del sitio. Esta página no es un tool que calcula ni muestra ese contenido.

Flujo de la página: paso 1 pide la vertical (grid de 4 tarjetas, sin tag de versión V1-V4, solo nombre y descripción). Paso 2 pide **nombre de la empresa** y **facturación anual aproximada** (select con 5 rangos), ambos obligatorios. **No pide nombre de la persona ni WhatsApp como campos del formulario** — Axel decidió sacarlos el 2026-07-05 porque son redundantes: al abrir WhatsApp para mandar el mensaje, el número del lead ya queda expuesto del lado de Axel sin necesidad de pedirlo antes. Al enviar, arma el mensaje de WhatsApp con empresa + vertical + facturación y redirige a `wa-redirect.html`. Axel manda el PDF manualmente por WhatsApp después de recibir el mensaje.

`wa-redirect.html` lee `sessionStorage.a13i_lm_source` para atribuir la `fuente` del webhook (en vez de asumir siempre `'ops-canvas'`), y reenvía `empresa`, `facturacion` y `vertical` como campos propios del payload del webhook, no solo dentro del texto del mensaje. Como ya no se recolectan nombre ni WhatsApp del lead en esta página, esos dos campos del payload llegan vacíos cuando la fuente es `quick-wins-ai` — es esperado, no un bug. `ops-canvas.html` no fue tocado y sigue cayendo en el fallback (`fuente: 'ops-canvas'`) porque no setea `a13i_lm_source`.

## Pendientes técnicos

1. **Webhook n8n del formulario de aplicación del root.** Sin esto, cada aplicación enviada se pierde. Prioridad máxima del sitio.
2. Webhook n8n de `calculadora-whatsapp.html` si esa versión se activa, alineando las keys de sessionStorage (`a13i_nombre`, `a13i_wa`, `a13i_ahorroMes`, `a13i_ahorroAnual`, `a13i_fuente`) con lo que lee `wa-redirect.html`.
3. Auditoría de terminología en `/calculadora`, `/ops-canvas`, `/quick-wins-ai` y `/thankyou`: "AI" → "IA", sacar "gratis/gratuita", revisar titles y metas.
4. Footer: `axellaban@gmail.com` → email de dominio propio.
5. og:image para previews en WhatsApp y LinkedIn (fondo oscuro, kicker de ICP como texto). `/quick-wins-ai` reutiliza el og-image genérico existente; no se generó uno específico.
6. Dominio viejo (funnel optin → calculadora ROI), si sigue publicado: redirect 301 hacia acá.
7. `/quick-wins-ai` no tiene webhook propio de "primer touch" (no llama a `kona-optin` al cargar, a diferencia de `calculadora.html`). Solo dispara webhook al llegar a `wa-redirect.html` tras el lead form. Si se quiere trackear vistas sin conversión, falta agregarlo.

## Nota técnica

web_fetch sobre deploys de Vercel devuelve solo texto parseado, sin CSS ni imágenes. Para revisión visual hace falta screenshot, HTML/CSS crudo o acceso al repo.
