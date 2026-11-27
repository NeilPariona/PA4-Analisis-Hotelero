# PA4 – Análisis y obtención de datos

## 1. Objetivo
Realizar una exploración inicial de los archivos recibidos para identificar su estructura, calidad, relaciones y capacidad para responder las preguntas del caso hotelero. El análisis se limita a la información presente en los archivos; no se estiman ni inventan datos ausentes.

## 2. Archivos recibidos y clasificación

| Archivo | Registros | Campos | Uso en el análisis |
|---|---:|---:|---|
| `reservas.csv` | 10,000 | 9 | Tabla de reservas: cliente, ubicación, moneda, habitación, noches, importe, canal y cancelación. |
| `moneyExhange.csv` | 10,000 | 7 | Operaciones de cambio: fecha, ubicación, moneda, tipo de turista, monto y tasa. |
| `Geography.txt` | 655 | 11 | Dimensión geográfica para identificar países y ubicaciones. |
| `Currency.txt` | 105 | 3 | Dimensión de monedas para traducir las claves de moneda. |
| `Date.xls` | 3,652 | 19 | Dimensión calendario. Se convirtió a `Date.xlsx` para facilitar su lectura desde Python. |
| `prestamo.xlsx` | 1,014 | 7 | Archivo de préstamos; no corresponde al análisis hotelero y se excluye. |

## 3. Obtención y lectura de los datos
Los archivos CSV se cargaron con pandas. Los archivos de texto `Geography.txt` y `Currency.txt` utilizan codificación UTF-16. El archivo `Date.xls` se convirtió a formato XLSX para su lectura. Las tablas se integraron mediante las claves `GeographyKey`, `CurrencyKey` y `DateKey`.

## 4. Estructura y relaciones identificadas

- `reservas.csv` se relaciona con `Geography.txt` por `GeographyKey`.
- `reservas.csv` se relaciona con `Currency.txt` por `CurrencyKey`.
- `moneyExhange.csv` se relaciona con `Geography.txt` por `GeographyKey`.
- `moneyExhange.csv` se relaciona con `Currency.txt` por `CurrencyKey`.
- `moneyExhange.csv` se relaciona con `Date.xls` por `DateKey`.

Las claves foráneas examinadas encontraron coincidencia del 100% en estas relaciones. Las dimensiones tienen claves únicas: 655 geográficas, 105 monedas y 3,652 fechas.

## 5. Limpieza y validación

- Se revisaron cantidad de filas, columnas, claves duplicadas y valores nulos.
- `reservas.csv` contiene 10,000 identificadores de reserva únicos y no presenta valores nulos en las nueve columnas recibidas.
- `moneyExhange.csv` contiene 10,000 identificadores de operación únicos y no presenta valores nulos en las siete columnas recibidas.
- Las claves `GeographyKey` y `CurrencyKey` de ambas tablas de hechos coinciden con sus dimensiones.
- Las fechas de `moneyExhange.csv` coinciden con la dimensión calendario.
- `id_cliente` se repite en reservas: hay 6,294 clientes distintos para 10,000 reservas. Esto indica que existen clientes con más de una reserva.
- `prestamo.xlsx` se excluyó por tratarse de información de préstamos, no de la operación hotelera.

## 6. Resultados exploratorios obtenidos

### 6.1 Reservas

- Se registran 10,000 reservas.
- 8,484 reservas tienen `cancelo_reserva = No` (84.84%).
- 1,516 reservas tienen `cancelo_reserva = Si` (15.16%).
- El promedio de noches reservadas es 7.50; el mínimo es 1 y el máximo 14.
- El importe promedio registrado en `monto_reserva_origen` es 2,553.92 unidades monetarias de origen. No se debe etiquetar como USD porque la tabla no contiene una conversión confirmada.
- El tipo de habitación con más reservas es Standard, con 4,491 (44.91%). Le siguen Deluxe, con 2,464; Junior Suite, con 1,524; Suite Ejecutiva, con 1,041; y Suite Presidencial, con 480.
- El canal con más reservas es Web, con 3,030 (30.30%). Le siguen Booking, con 1,928; App, con 1,562; Expedia, con 1,435; Call Center, con 1,028; y Agencia, con 1,017.
- Estados Unidos es el país con más reservas registradas: 5,674. Este resultado mide volumen de reservas, no número de llegadas ni de clientes que no se presentaron.

### 6.2 Cancelaciones por canal

| Canal | Reservas | Cancelaciones | Tasa de cancelación |
|---|---:|---:|---:|
| App | 1,562 | 249 | 15.94% |
| Web | 3,030 | 474 | 15.64% |
| Expedia | 1,435 | 217 | 15.12% |
| Call Center | 1,028 | 150 | 14.59% |
| Agencia | 1,017 | 148 | 14.55% |
| Booking | 1,928 | 278 | 14.42% |

La tasa de cancelación más alta corresponde a App (15.94%), aunque Web tiene el mayor número absoluto de cancelaciones (474) debido a su mayor volumen de reservas. Cancelación y No Show son conceptos diferentes: estos datos no permiten afirmar que una reserva no cancelada terminó en llegada o que una cancelada sea un huésped No Show.

### 6.3 Cambio de moneda

- Se registran 10,000 operaciones entre 2005 y 2014.
- El tipo de turista más frecuente es Vacaciones, con 4,492 operaciones (44.92%); Negocios registra 2,513; Familiar, 2,010; y Estudiante, 985.
- El monto promedio de origen de todas las operaciones es 2,529.86 unidades monetarias de origen.
- La dimensión de fechas permite agrupar las operaciones por año, mes y otros atributos de calendario.
- La columna `tasa_cambio_usd` está disponible, pero antes de calcular un equivalente en dólares debe confirmarse si representa unidades de USD por unidad de moneda de origen o la relación inversa. Por ello, el dashboard muestra montos en moneda de origen y no los presenta como USD.

## 7. Alcance respecto a las preguntas del PA4

Con los archivos actuales se pueden analizar el volumen de reservas, cancelaciones, canales, países con mayor cantidad de reservas, noches, tipo de habitación, importes de reserva y operaciones de cambio por tipo de turista, moneda y fecha.

No se pueden responder de manera válida las preguntas que requieren:

- **Llegadas reales, No Show, hora promedio de llegada y Late Check-In:** falta la tabla de check-in con `Llego`, `LateCheckIn`, `FechaCheckIn` y `HoraLlegada`.
- **Ingresos y frecuencia de consumo por categoría, método de pago, ticket promedio y gasto por nacionalidad:** falta la tabla de consumos del hotel con categoría, monto, método de pago, fecha y reserva relacionada.
- **Relación entre noches y gasto total real del huésped, y servicios adicionales por habitación:** se requiere integrar consumos con reservas mediante `ReservaID`.
- **Datos de clientes y nacionalidad asociada a cada cliente:** se requiere la tabla de clientes y confirmar la relación con las reservas.

Por tanto, los resultados de cancelación de este análisis no deben presentarse como porcentaje de No Show. Tampoco debe inferirse el gasto dentro del hotel usando únicamente el monto de la reserva o el monto de cambio de moneda.

## 8. Conclusión
Los cinco archivos relacionados con reservas, cambio de moneda y dimensiones presentan claves integrables y, en las tablas de hechos revisadas, no se encontraron valores nulos ni identificadores duplicados. El análisis preliminar permite describir reservas, cancelaciones y operaciones de cambio. Sin embargo, para completar las 13 preguntas del caso hotelero se necesita incorporar las tablas de clientes, check-in y consumos (o la base de datos Access que las contiene). El dashboard Streamlit incluido presenta únicamente métricas respaldadas por los archivos disponibles y señala explícitamente las limitaciones.
