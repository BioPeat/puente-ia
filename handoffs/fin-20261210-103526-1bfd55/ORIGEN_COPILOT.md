# Tarea iniciada desde Copilot

- **ID:** fin-20261210-103526-1bfd55
- **Modo de origen:** `copilot_from_scratch`
- **Proyecto:** Finanzas
- **Repositorio:** https://github.com/BioPeat/Finanzas.git
- **Rama:** main
- **Commit base (`source_commit`):** `e12111dce2f7e58c69c8ac656d036b63f2a77d37`
- **Registrado (UTC):** 2026-12-10T13:02:15.131635+00:00

## Respuesta original de Copilot

# Finanzas v12 rev 27 · Encargo 2026-12-10

## 1. Traspasos a tus cuentas ya no son gasto
- `categorize()` reconoce «TRANSFERENCIA (INMEDIATA) A FAVOR DE / DE <titular>» cuando el titular eres tú → «Entre tus cuentas» (tipo interno: no suma en gastos, ingresos ni «Te queda»). Tus reglas manuales siguen teniendo prioridad (puedes pasar una a «Inversión»).
- Titulares: nuevo ajuste «Tus nombres como titular» (Ajustes) y aviso en Movimientos «¿«X» eres tú? · Sí, soy yo / No», que reclasifica en un toque y se puede deshacer. El titular del Excel de Santander se guarda solo. El nombre NO se escribe en el código (repo público): queda en tus datos cifrados.
- `merchantOf` ya entiende «TRANSFERENCIA INMEDIATA …» (antes el comercio salía como «Transferencia inmediata a favor de Diego»).
- Filtro «Internos»: muestra el desglose de traspasos y al cambiar de tipo se quita una categoría incompatible (adiós a «Internos + Otros gastos = nada»).

## 2. Movimientos: barras y calendario legibles
- Al tocar/pasar por una barra, el detalle va en una franja fija bajo la gráfica (Ingresos verde · Gastos rojo · Neto), sin globo azul que tape «Te queda». El globo genérico de otros gráficos pasa a superficie neutra con buen contraste en claro y oscuro.
- Calendario: cada día muestra +X en verde y −X en rojo, más grandes; sin mapa de calor ambiguo; día seleccionado con detalle debajo.

## 3. Derivados: botones
- «Gráfico» abre el gráfico de velas de la posición (BTC) y sube hasta él (antes solo cambiaba una variable sin mostrar nada).
- «Exchange» → OKX (`okx.com/trade-margin/btc-usdc`); también Bybit y Kraken Futures. Las posiciones manuales sin exchange ya no muestran ese botón.
- «Capital / MMR 917 € (5.860 %)» → «Capital propio 917 € · Margen 59× el mínimo».

## 4. Simulador
- Cálculos verificados con tu posición (0,03806 BTC, deuda 819 $, BTC 47.663 $): +100 % → +1.814 $ ≈ +1.671 €; colchón 76,3 %; liquidación 22.651 $ (la tarjeta). No había error de cálculo: el problema era de presentación.
- Rediseño: frase «Si las criptos suben X %, BTC pasaría de A a B», resultado grande (antes → después, ± € y %), desglose «sin préstamo / con préstamo», y por posición una barra visual con zona de liquidación, precio hoy y del escenario, «caída que aguanta hoy → en el escenario» y estado (A salvo / Muy cerca / Se liquida).

## Revisión de diseño
Centrada en los gráficos y pantallas tocados (contraste, leyendas, colores de ingresos/gastos, jerarquía del simulador). No se ha rediseñado el resto de pantallas para no romper nada.

## Archivos
css/app.css, js/app.js, js/charts.js, js/finance.js, js/importers.js, js/live.js, js/state.js, js/views-desktop.js, js/views-mobile.js, sw.js (caché finanzas-v12-27), CONTEXTO_FINANZAS.md y MAPA_DEL_CODIGO.md (regenerados con tools/). Worker sin cambios.

## Tras aplicar
Abre Movimientos → pulsa «Sí, soy yo» en el aviso (o escribe tu nombre en Ajustes).

## Pruebas reportadas por Copilot

# Pruebas

## Ejecutadas (Copilot, Chromium headless, 390×844 y 1440×900, claro y oscuro)
- `node --check` de todos los js/*.js y sw.js: OK.
- Datos de prueba con tus movimientos (−100 € 19 nov, −1.000 € 3 dic) y posición OKX 0,03806 BTC / 819 USDC:
  - Dic antes: gasto 1.047 € (todo «Otros»). Tras «Sí, soy yo»: gasto 19 €, «Te queda» +201 €; las 3 transferencias → «Entre tus cuentas». Nov: −100 € fuera del gasto.
  - Barras: franja del 26 nov = Ingresos +359,75 € · Gastos −39,40 € · Neto +320,35 € (coincide con la captura).
  - Calendario y filtro «Internos»: desglose «Entre tus cuentas 100 €» en noviembre.
  - Derivados: «Exchange» → https://www.okx.com/trade-margin/btc-usdc; «Gráfico» abre Directo con el gráfico de BTC.
  - Simulador +100 %: 917 € → 2.588 € (+1.671 €), colchón 76,3 %; −60 %: liquidada, aviso visible.
  - Recorrido Inicio, Cuentas, Copiloto, Presupuestos, Impuestos y Ajustes sin errores de JavaScript (solo fallos de red esperados en el sandbox).

## Pendiente (hazlo en Antigravity, que tiene los archivos que no me llegaron)
- `node .agents/skills/verificar-cambios/scripts/check-static.mjs`
- `node tests/worker_smoke.mjs` (Worker sin cambios)
- `python tests/smoke.py` y revisión visual con datos reales. Hasta que no salga TODO OK, no doy por cerrado el cambio.
