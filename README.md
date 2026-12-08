# Mis Finanzas · datos públicos

Archivos públicos que usa la app **Mis Finanzas** (Android). No contiene código ni datos de ningún usuario.

- **`tasas.json`** — tasas de referencia de los bancos. La app lo descarga una vez por semana para actualizar las tasas sin sacar una versión nueva. La descarga no envía ningún dato.
- **`privacidad.md`** — política de privacidad de la app.

## Formato de `tasas.json`

```json
{
  "version": 1,
  "actualizado": "AAAA-MM-DD",
  "bancos": [
    {
      "nombre": "Openbank",
      "tramos": [ { "hasta": 3000000, "tasaPb": 1300 }, { "tasaPb": 650 } ],
      "baseDias": 360,
      "nota": "Texto que se muestra al elegir el banco",
      "requisito": { "compras": 1, "montoMinimo": 0, "modo": "DESDE_CUMPLIR", "tasaSinCumplirPb": 650 }
    }
  ]
}
```

- Los montos van en **centavos** (`3000000` = $30,000) y las tasas en **puntos base** (`1300` = 13 %).
- `hasta` vacío = sin tope (último tramo).
- `modo`: `DESDE_CUMPLIR` (la tasa promocional corre desde el día siguiente a la compra) o `MES_COMPLETO` (si se cumple en el mes, aplica todo el mes).
- **Cambia `actualizado` cada vez que edites el archivo**: la app avisa del cambio de tasa una vez por cada fecha.
- El nombre del banco debe ser igual al del catálogo de la app (por ejemplo `Nu`, `Openbank`, `Mifel`). Si es nuevo, se agrega al catálogo.
