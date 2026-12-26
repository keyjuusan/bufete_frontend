
**Para soportar tanto honorarios fijos como a valor resulta sin complicar tus tablas actuales, lo ideal es configurar las condiciones del pacto en `Servicios_contrato` y hacer que `Cuota_honorarios` acepte tanto cuotas precalculadas como cuotas generadas al cierre del juicio.**

Así es como puedes estructurar los campos en Django para cubrir los tres escenarios reales de un bufete en Chile (solo fijo, solo a resulta, o mixto):

1. En `Servicios_contrato` (Las reglas del acuerdo)

Aquí defines qué se acordó cobrar por cada servicio contratado:

- `modalidad_cobro`: `CharField` con opciones:
    - `FIJO` (Monto cerrado, pago contado o en cuotas).
    - `RESULTA` (100% sujeto a porcentaje de éxito).
    - `MIXTO` (Un monto fijo inicial + un porcentaje a resulta).
- `monto_fijo`: `DecimalField(max_digits=12, decimal_places=2, default=0)` — El monto fijo total acordado (en CLP o UF).
- `porcentaje_resulta`: `DecimalField(max_digits=5, decimal_places=2, null=True, blank=True)` — Ej. `20.00` para representar un 20%.
- `monto_obtenido_juicio`: `DecimalField(max_digits=14, decimal_places=2, null=True, blank=True)` — Se llena al final del caso cuando se conoce cuánto ganó el cliente (sentencia o acuerdo).

2. En `Cuota_honorarios` (Los cobros individuales)

Aquí se registran los pagos reales que el cliente debe realizar, diferenciando si la cuota nació al firmar el contrato o al ganar el juicio:

- `tipo_cuota`: `CharField` con opciones:
    - `FIJA` (Generada al crear el contrato).
    - `RESULTA` (Generada al cerrar el expediente con éxito).
- `numero_cuota`: `PositiveIntegerField` (Ej. 1, 2, 3...).
- `monto`: `DecimalField(max_digits=12, decimal_places=2)` — Para cuotas fijas se calcula al firmar; para la cuota a resulta se calcula automáticamente (`monto_obtenido_juicio * (porcentaje_resulta / 100)`).
- `fecha_vencimiento`: `DateField(null=True, blank=True)` — En las fijas es una fecha exacta del calendario; en la de resulta puede quedar `null` hasta que salga la sentencia o el pago del tribunal.
- `estado`: `CharField` (`PENDIENTE`, `POR_LIQUIDAR`, `PAGADA`, `ANULADA`).

Flujo de trabajo en tu sistema

1. **Al firmar el contrato:** Si el servicio es `FIJO` o `MIXTO`, el sistema genera automáticamente las `Cuota_honorarios` de tipo `FIJA` (y con el pago de la primera se dispara la creación de tu entidad `Expediente`). Si tiene componente `RESULTA`, puedes dejar creada una cuota en estado `POR_LIQUIDAR` (con monto `0` o `null`) como recordatorio de que hay un cobro pendiente al cierre.
2. **Al ganar el juicio (cierre de `Causa` / `Expediente`):** El abogado registra el `monto_obtenido_juicio` en `Servicios_contrato`. El backend multiplica ese monto por `porcentaje_resulta`, actualiza la cuota `RESULTA` con el valor final y le asigna fecha de cobro.
3. **Si el juicio se pierde:** El abogado marca el resultado como perdido (`monto_obtenido_juicio = 0`) y la cuota `RESULTA` pasa automáticamente a estado `ANULADA`.