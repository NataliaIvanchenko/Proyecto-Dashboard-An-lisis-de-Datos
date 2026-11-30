# Superstore: estudio de ventas y rentabilidad

## Qué se quiere averiguar

El propósito del trabajo es descubrir qué categorías, regiones y tipos de cliente generan más ventas y más beneficio, y ver de qué manera los descuentos influyen en la rentabilidad.

## Datos de partida

Los datos proceden del archivo [superstore.csv del repositorio de ANAPBORGES en GitHub](https://github.com/ANAPBORGES/tableau-sales-profitability-dashboard/blob/main/data/superstore.csv). Corresponden a una tienda ficticia situada en Estados Unidos y cubren el periodo 2015–2018.

Se ha trabajado con el conjunto entero, sin muestreo: **9.994 líneas de venta que pertenecen a 5.009 pedidos diferentes**. Conviene tener en cuenta que cada fila es una línea dentro de un pedido y no el pedido completo. Todos los importes se expresan en dólares estadounidenses (USD).

## Cómo se prepararon los datos

En primer lugar, la hoja **Datos originales** guarda las 21 columnas de la fuente sin cambios. Para el análisis se seleccionaron 11 de ellas y se añadió una columna con el año del pedido, de modo que la tabla de trabajo tiene 12 columnas. Las categorías, subcategorías, regiones y tipos de cliente se pasaron al español.

A continuación se revisaron los identificadores, los valores vacíos, las fechas y los campos numéricos, y se asignó a fechas e importes el tipo y el formato correctos en Excel. La hoja **Datos limpios** se convirtió en tabla de Excel para que todas las tablas dinámicas partan del mismo origen.

Por último, se agruparon las ventas, el beneficio y el número de líneas por categoría, región, año, subcategoría, descuento y tipo de cliente. El margen se obtiene dividiendo el **beneficio total entre las ventas totales**; no es la media de los márgenes de cada línea.

### Revisión de calidad

La hoja **Limpieza** recoge lo que se comprobó y qué se decidió en cada caso:

| Aspecto revisado | Hallazgo y decisión tomada |
|---|---|
| Vacíos | Faltan 11 códigos postales. Las columnas que intervienen en el análisis no tienen nulos. Como el código postal no se usa, esos huecos se dejan tal cual y no se rellenan con valores inventados. |
| Códigos postales | 438 códigos tienen solo cuatro caracteres. Se mantiene el texto exacto del archivo de origen, vacíos incluidos. |
| Duplicados | No aparecen filas duplicadas por completo ni identificadores de línea repetidos. Dos líneas coinciden si se ignora su identificador, pero se mantienen: sus identificadores son distintos y no hay forma de confirmar que se trate de un error. |
| Fechas | Todas las fechas son válidas y ningún envío es anterior a su pedido. Algunos pedidos de finales de 2018 se enviaron en enero de 2019. |
| Rangos | Ventas y cantidades son siempre positivas, las cantidades son números enteros y los descuentos van del 0 % al 80 %. |
| Pérdidas | Hay 1.871 líneas con beneficio negativo y se mantienen todas, ya que son imprescindibles para analizar la rentabilidad. |

## Resultados

Las cifras de este apartado se calculan sobre el total de los datos, sin aplicar ningún filtro.

| Métrica | Valor |
|---|---:|
| Ventas | 2.297.200,86 USD |
| Beneficio | 286.397,02 USD |
| Margen | 12,47 % |
| Líneas de venta | 9.994 |

### Por categoría y subcategoría

La categoría que más vende es **Tecnología**, con 836.154,03 USD, y también la que más beneficio deja: 145.454,95 USD, lo que supone un margen del 17,40 %. Muy cerca está **Material de oficina**, con un margen del 17,04 %.

El caso de **Muebles** es distinto: aunque sus ventas llegan a 741.999,80 USD, el beneficio se queda en 18.451,27 USD y el margen en un 2,49 %. La explicación está en dos subcategorías con pérdidas: **Mesas, con −17.725,48 USD**, y **Librerías, con −3.472,56 USD**, cuyos márgenes son del −8,56 % y del −3,02 %. Si la categoría sigue en positivo es porque el resto de sus subcategorías compensa esas pérdidas.

### Efecto de los descuentos

Sin descuento se registran 4.798 líneas, que aportan 320.987,60 USD de beneficio con un margen del 29,51 %. Con descuentos mayores del 0 % y de hasta el 20 % hay 3.803 líneas, y el margen sigue siendo positivo, del 11,91 %.

La situación cambia a partir de ahí: las líneas con descuentos de más del 20 % y hasta el 40 % acumulan una pérdida de 35.817,47 USD. Además, **todas las 66 líneas vendidas con un 50 % de descuento dan pérdidas**, por un total de 20.506,43 USD. Se observa, por tanto, que a mayor descuento menor rentabilidad. Aun así, esta comparación no basta para afirmar que el descuento sea la única causa, porque en cada tramo se venden productos distintos.

### Por cliente, región y año

El cliente **Particular** es el que más compra, con 1.161.401 USD en ventas, pero su margen (11,55 %) queda por debajo del de **Empresa** (13,03 %) y del de **Oficina en casa** (14,03 %).

Entre las regiones, **Oeste** está en primer lugar tanto en ventas (725.457,82 USD) como en beneficio (108.418,45 USD). En el extremo opuesto, **Centro** tiene el margen más bajo, un 7,92 %, mientras que el de Oeste alcanza el 14,94 %.

En cuanto a la evolución anual, **2018** es el mejor año, con 733.215,26 USD de ventas y 93.439,27 USD de beneficio. El crecimiento no fue constante: de 2015 a 2016 las ventas descendieron de 484.247,50 USD a 470.532,51 USD, y solo después subieron en 2017 y 2018.

### Recomendaciones

- Estudiar los precios, los costes y los descuentos de Mesas y Librerías, que es donde se concentran las pérdidas de Muebles.
- Antes de ofrecer un descuento alto, calcular qué margen se espera obtener, en lugar de guiarse únicamente por el volumen de ventas.
- Revisar qué productos se venden y qué descuentos se aplican en Centro y al cliente Particular antes de concluir que sus márgenes más bajos se deben a la región o al tipo de cliente.

## Estructura del libro de Excel

**ventas_superstore.xlsx** se compone de cinco hojas:

- **Dashboard**, con cuatro indicadores, seis gráficos y cuatro segmentadores.
- **Tablas dinámicas**, con siete tablas que comparten el mismo origen.
- **Limpieza**, donde se documentan las comprobaciones, sus resultados y las decisiones.
- **Datos limpios**, con las 9.994 líneas listas para analizar.
- **Datos originales**, con la fuente completa.

Los cuatro segmentadores (**Año, Región, Categoría y Tipo de cliente**) actúan a la vez sobre las tablas dinámicas, los indicadores y los gráficos. Para volver a ver todos los datos, basta con pulsar el icono de borrar filtro de cada segmentador.

![Vista del dashboard sin filtros](dashboard.png)
