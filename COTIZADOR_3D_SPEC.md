# COTIZADOR 3D — especificación de migración V2.0

## 1. Alcance y fuente de verdad

Referencia: bloque interactivo «Artifact — 3D Print Cost Calculator V2.0», encabezado visual «3D Print Studio», desarrollado en esta conversación. Moneda CAD, impresora Creality CR-10 SE, Toronto, objetivo mixto (hobby y negocio ocasional). El objetivo no es una variable de cálculo. Esta especificación preserva el comportamiento existente; no implementa ni rediseña la PWA. Las cotizaciones manuales y el catálogo por alturas posteriores no son la fuente de verdad. El archivo fuente adjunto transcribe los estados y la lógica JavaScript; no se dispone de una exportación completa del runtime ni de la implementación de los componentes visuales originales.

## 2. Variables de entrada y estado inicial

Todos los estados numéricos de entrada son cadenas salvo `risk` (número); `settings` es booleano.

| Variable | Predeterminado | Unidad / significado |
|---|---|---|
| material | PLA | PLA o PETG |
| grams | 44.62 | g por pieza o lote |
| hours | 2 | horas por pieza o lote |
| minutes | 47 | minutos por pieza o lote |
| qty | 1 | piezas |
| mode | unit | unit: una pieza; batch: lote |
| design | 0 | minutos totales de diseño |
| manual | 0 | minutos totales de trabajo manual |
| extra | 0 | CAD totales adicionales |
| power | 150 | W promedio estimado |
| pla | 25 | CAD/kg |
| petg | 25.5 | CAD/kg |
| machine | 615.85 | CAD, inversión inicial |
| life | 3000 | horas de vida contable estimada |
| maint | 0.15 | CAD/h de máquina |
| labor | 25 | CAD/h de trabajo humano |
| risk | 10 | porcentaje; deslizador 0–40, paso 1 |
| retail | 3.50 | CAD/h de máquina, recargo comercial |
| friend | 1.75 | CAD/h de máquina, recargo amigo/colega |
| tariff | 0.20 | CAD/kWh o selector custom |
| custom | 0.20 | CAD/kWh personalizado |
| settings | false | configuración avanzada oculta |

El peso original de la primera consulta fue 46.62 g; V2.0 inicia en 44.62 g por la edición registrada. Una interacción posterior dejó 63.25 g y 3h33m; la cotización solicitada posteriormente fue 3h03m. No son nuevos valores predeterminados.

## 3. Fórmulas exactas y orden de cálculo

```javascript
const n=v=>Math.max(0,Number(v)||0);
const q=Math.max(1,Math.floor(n(qty)));
const mult=mode==="unit"?q:1;
const t=(n(hours)+n(minutes)/60)*mult;
const g=n(grams)*mult;
const kwh=t*n(power)/1000;
const f=g/1000*n(material==="PLA"?pla:petg);
const e=kwh*n(tariff==="custom"?custom:tariff);
const d=t*n(machine)/Math.max(1,n(life));
const m=t*n(maint);
const r=(f+e+d+m)*risk/100;
const l=(n(design)+n(manual))/60*n(labor);
const total=f+e+d+m+r+l+n(extra);
const p1=Math.ceil((total+t*n(retail))*2)/2;
const p2=Math.ceil((total+t*n(friend))*2)/2;
const money=v=>"$"+v.toFixed(2);
```

- `n`: convierte con Number; valores negativos, vacíos o NaN pasan a cero. No existe validación explícita de infinito ni límite superior. `q` trunca hacia abajo y exige mínimo 1.
- `mult`: multiplica peso y tiempo por cantidad únicamente en modo unit. En batch los datos son totales. Los minutos pueden superar 59; no hay restricción explícita.
- `t`: horas totales de máquina; `g`: gramos totales; `kwh`: energía estimada en kWh.
- `f`: material; `e`: electricidad; `d`: depreciación lineal (sin valor residual; divisor mínimo 1); `m`: mantenimiento; `r`: reserva para fallos; `l`: trabajo humano y diseño; todos en CAD.
- `total`: costo completo del pedido. Reserva aplicada solo a f+e+d+m, no a mano de obra ni extras. Es un recargo porcentual, no un modelo probabilístico de reimpresión.
- `p1`, `p2`: costo completo más recargo por hora total de máquina; redondeo hacia arriba al siguiente múltiplo de 0.50 CAD (si ya es múltiplo, se conserva, sujeto a aritmética JavaScript). No redondear componentes antes de sumar.
- Costo unitario = total/q; precio unitario = p1/q o p2/q; ganancia = precio-total; margen = precio ? (precio-total)/precio*100 : 0. Mostrar margen con un decimal. No confundir margen con recargo sobre costo.
- `money` usa toFixed(2) y prefijo $. El reporte muestra tiempo con tres decimales y peso con dos. La interfaz muestra kWh con tres decimales y tiempo como Math.floor(Math.round(t*60)/60) horas y Math.round(t*60)%60 minutos.

## 4. Electricidad TOU

Valores históricos incluidos en el selector V2.0 (no verificados nuevamente):

| Opción | CAD/kWh |
|---|---:|
| Provisión general (predeterminada) | 0.20 |
| Off-Peak | 0.091 |
| Mid-Peak | 0.146 |
| On-Peak | 0.189 |
| Personalizada | custom, inicial 0.20 |

El mensaje original atribuyó estas tarifas a Toronto Hydro desde 2026-11-01 y horario de invierno hasta 2027-04-30. Horario mostrado: laborables 00–07 off, 07–11 on, 11–17 mid, 17–19 on, 19–24 off; fines de semana y festivos off todo el día. Referencia histórica: https://www.torontohydro.com/for-home/rates. No se confirma aquí la exactitud ni vigencia de los valores históricos. El horario era informativo, fuera del bloque de cálculo. La aplicación NO selecciona automáticamente por fecha/hora, NO divide trabajos entre franjas, NO calcula cargos adicionales ni impuestos. Una única tarifa elegida se aplica a todo el trabajo. La provisión de 0.20 es una estimación, no una tarifa TOU oficial.

## 5. Reglas comerciales y límites

Precio comercial y amigo/colega comparten todos los costos; únicamente cambia el recargo por hora de máquina. Amigos y colegas son una sola categoría. No hay descuento porcentual fijo, mínimo de pedido, impuesto, envío, pintura ni embalaje automáticos; pueden introducirse extras manualmente. Mano de obra y diseño son totales del pedido incluso en modo unit. No se multiplica por cantidad. No existe seguimiento de depreciación acumulada ni recuperación real de inversión. Ganancia estimada antes de impuestos. Sin persistencia, inventario, clientes, historial, autenticación, sincronización, exportación Excel, instalación offline ni integración con slicer. Estas funciones se discutieron como futuras, no implementadas.

## 6. Interfaz visual existente

Tarjeta vertical adaptable, título «3D Print Studio», subtítulo «Creality CR-10 SE · Toronto · CAD», icono de impresora a la derecha. Separadores horizontales entre bloques. Orden:

1. Datos de impresión: selector segmentado PLA/PETG, precio por kg, radio una pieza/todo el lote. Cuadrícula de dos columnas: gramos/cantidad, horas/minutos, diseño total/trabajo manual total. Otros costos y selector eléctrico a ancho completo. Campo personalizado visible solo cuando se selecciona custom.
2. Botón de contorno «Configuración avanzada» con icono de ajustes; alterna a «Ocultar parámetros». Panel oculto inicialmente, fondo secundario, esquinas redondeadas, cuadrícula de dos columnas: PLA/PETG, valor impresora/vida útil, potencia/mantenimiento, mano de obra/recargo comercial, recargo amigos. Deslizador de reserva con porcentaje visible.
3. Resumen en tres columnas: filamento total, tiempo total, energía. Costo de producción destacado y costo unitario secundario.
4. Barra horizontal apilada de 18 px, segmentos proporcionales al costo, sin segmentos de valor cero; leyenda con cuadrados de 10 px y valores alineados a la derecha. Colores exactos:

| Componente | Hex |
|---|---|
| Filamento | #64748b |
| Electricidad | #eab308 |
| Depreciación | #3b82f6 |
| Mantenimiento | #14b8a6 |
| Reserva para fallos | #f97316 |
| Mano de obra y diseño | #8b5cf6 |
| Otros costos | #94a3b8 |

5. Precios recomendados: dos tarjetas con borde, esquinas redondeadas; cliente normal a izquierda (precio con color semántico success), amigo/colega a derecha (color predeterminado). Precio destacado, unitario, separador, ganancia, margen y barra de margen verde #16a34a de 7 px sobre fondo terciario. Botón de contorno «Cotización» con icono copiar en cada tarjeta.
6. Botón de contorno a ancho completo «Copiar reporte completo de costos» con icono portapapeles. Pie «Moneda CAD · Precios antes de impuestos · Redondeo hacia arriba a $0.50».

Tipografía, colores semánticos de tema, medidas exactas de fuentes, bordes y breakpoints dependen del entorno original; no están disponibles como CSS. Jerarquía: encabezado xl, títulos de sección md, métricas lg, precios y costo total 2xl, etiquetas y captions secundarios. No se debe inventar equivalencia pixel-perfect.

## 7. Funcionalidades y textos de copia

Recálculo inmediato al editar entradas; cambio de material, modo, tarifa, configuración y reserva. Copia al portapapeles (no envía mensajes ni guarda pedidos). Plantilla de ambos botones de cotización, usando el precio de la categoría correspondiente:

```text
COTIZACIÓN IMPRESIÓN 3D
Material: [material]
Cantidad: [q]
Precio unitario: CAD [money(precio/q)]
Precio total: CAD [money(precio)]
```

Reporte completo:

```text
REGISTRO DE IMPRESIÓN 3D
Impresora: Creality CR-10 SE
Material: [material]
Cantidad: [q]
Filamento: [g.toFixed(2)] g
Tiempo: [t.toFixed(3)] h
Filamento: [money(f)]
Electricidad: [money(e)]
Depreciación: [money(d)]
Mantenimiento: [money(m)]
Reserva para fallos: [money(r)]
Mano de obra y diseño: [money(l)]
Otros costos: [money(n(extra))]
Costo total: [money(total)]
Precio comercial: [money(p1)]
Precio amigo: [money(p2)]
```

## 8. Casos de validación

Resultados recalculados con las fórmulas V2.0, sin redondeo intermedio. Todos los parámetros no mencionados mantienen su valor inicial. Importes en CAD.

| Caso | g total | h total | kWh | f | e | d | m | r | l | extra | total | p1 | p2 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Inicial 44.62 g, 2h47 | 44.62 | 2.783 | 0.417 | 1.12 | 0.08 | 0.57 | 0.42 | 0.22 | 0.00 | 0.00 | 2.41 | 12.50 | 7.50 |
| Consulta original 46.62 g | 46.62 | 2.783 | 0.417 | 1.17 | 0.08 | 0.57 | 0.42 | 0.22 | 0.00 | 0.00 | 2.46 | 12.50 | 7.50 |
| 15 cm: 63.25 g, 3h03 | 63.25 | 3.050 | 0.457 | 1.58 | 0.09 | 0.63 | 0.46 | 0.28 | 0.00 | 0.00 | 3.03 | 14.00 | 8.50 |
| Estado posterior 3h33 | 63.25 | 3.550 | 0.532 | 1.58 | 0.11 | 0.73 | 0.53 | 0.29 | 0.00 | 0.00 | 3.24 | 16.00 | 9.50 |
| 3 piezas unit | 133.86 | 8.350 | 1.252 | 3.35 | 0.25 | 1.71 | 1.25 | 0.66 | 0.00 | 0.00 | 7.22 | 36.50 | 22.00 |
| 3 piezas batch | 44.62 | 2.783 | 0.417 | 1.12 | 0.08 | 0.57 | 0.42 | 0.22 | 0.00 | 0.00 | 2.41 | 12.50 | 7.50 |
| PETG, off-peak, 10 min diseño + 20 manual, extra 2 | 44.62 | 2.783 | 0.417 | 1.14 | 0.04 | 0.57 | 0.42 | 0.22 | 12.50 | 2.00 | 16.88 | 27.00 | 22.00 |
| Cero peso y tiempo | 0.00 | 0.000 | 0.000 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |

### Discrepancias conocidas y criterios de aceptación

Las tablas manuales posteriores contienen redondeos y estimaciones independientes. No deben convertirse en reglas de la aplicación. Por ejemplo, el caso de 13 cm se publicó con costo 2.41 y precio comercial 12.50; el resultado exacto de V2.0 es el de la primera fila anterior. Las proyecciones de altura 17–20 cm no pertenecen al cotizador y no existe una fórmula de escalado implementada. Los casos anteriores son referencias calculadas, no pruebas de ejecución del runtime visual original. La futura implementación debe conservar fórmulas, defaults, comportamiento de lote, redondeo y textos; no incorporar mejoras sin autorización. La especificación no contiene código de instalación PWA, service worker, manifest ni almacenamiento, porque no existían en V2.0.
