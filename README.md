# Proyecto Júpiter: ¿pierde Mercadona clientes por sus precios?

![Python](https://img.shields.io/badge/Python-pandas-3776AB?logo=python&logoColor=white)
![Web scraping](https://img.shields.io/badge/Web%20scraping-requests%20%C2%B7%20Selenium-43B02A)
![Power BI](https://img.shields.io/badge/Power%20BI-DAX-F2C811?logo=powerbi&logoColor=black)
![Estado](https://img.shields.io/badge/estado-terminado-34D399)

> **Resumen ejecutivo**
> - **El precio no parece la causa principal.** Mercadona es la cadena más barata en **18 de las 20 comparaciones** en las que están las cuatro cadenas. Con Mercadona = 100, Dia está en **124**, Consum en **145** y Carrefour en **169**.
> - **El riesgo está en la marca blanca.** Comparando solo marcas propias, la de Dia es un **5 % más barata** que la de Mercadona y la de Consum, un **8 %**.
> - **El surtido es más corto:** 4.336 productos frente a los 8.932 de Consum, y un 23 % menos que en 2022.

Análisis de precios, surtido y marca propia de Mercadona frente a Carrefour, Dia y Consum, con **70.285 precios** de **59.896 productos**. Proyecto en equipo de cuatro personas del Máster en Data Analytics de PontIA.

![Dashboard: página Inicio](images/1.png)

---

## Índice

1. [El problema de negocio](#1-el-problema-de-negocio)
2. [Resultados clave](#2-resultados-clave)
3. [Recomendaciones](#3-recomendaciones)
4. [El dashboard](#4-el-dashboard)
5. [Cómo lo hicimos](#5-cómo-lo-hicimos)
6. [Limitaciones](#6-limitaciones)
7. [Estructura del repositorio](#7-estructura-del-repositorio)
8. [Cómo reproducirlo](#8-cómo-reproducirlo)
9. [Equipo y autor](#9-equipo-y-autor)

---

## 1. El problema de negocio

El caso plantea que Mercadona ha subido sus precios y sospecha que por eso pierde clientes. El análisis responde a cuatro preguntas:

| Pregunta | Respuesta |
|---|---|
| ¿Es más cara que su competencia? | No. Es la más barata en 18 de 20 comparaciones |
| ¿Ha subido más sus precios? | No. Su mediana sube un 4 % desde 2021-22, frente al 12 % de Dia y el 31 % de Carrefour |
| ¿Es competitiva su marca propia? | Frente a Carrefour, sí. Frente a Dia y Consum, ya no |
| ¿Ofrece menos variedad? | Sí. Consum tiene el doble de productos |

### Los datos

| Fuente | Periodo | Contenido |
|---|---|---|
| Histórico del caso | Marzo de 2021 – septiembre de 2022 | 8,2 millones de registros de Mercadona, Carrefour y Dia |
| Mercadona (API) | Julio y septiembre de 2026 | Catálogo y precios |
| Carrefour (scraping) | Agosto y septiembre de 2026 | Catálogo parcial y precios |
| Dia (scraping) | Julio, septiembre y octubre de 2026 | Alimentación y bebidas |
| Consum (API) | Octubre de 2026 | Catálogo y precios |

---

## 2. Resultados clave

**Índice = mediana del competidor ÷ mediana de Mercadona × 100**, con precios por kilo, litro o unidad de septiembre de 2026.

| Cadena | Índice general | Índice solo marca propia | Peso de la marca propia | Productos comparados |
|---|---:|---:|---:|---:|
| **Mercadona** | **100** | **100** | **63 %** | **4.336** |
| Dia | 124 | 95 | 39 % | 3.069 (solo alimentación y bebidas) |
| Consum | 145 | 92 | 17 % | 8.932 |
| Carrefour | 169 | 117 | 28 % | 4.626 (catálogo parcial) |

- **Buena parte de la ventaja de Mercadona viene de vender mucha marca propia**, no de que esa marca sea la más barata.
- **Los frescos son su punto más ajustado frente a Dia:** la fruta y verdura está a la par (índice 100) y la carne, solo un 4 % por debajo.
- **Cacao, café e infusiones** es la única categoría comparable en la que hay cadenas más baratas: Consum un 17 % y Dia un 4 %.
- **Los precios de 2026 son estables:** el 87 % de los productos de Mercadona costaba lo mismo en julio que en septiembre.

### Una compra semanal

Lo que cuesta la misma cesta familiar de ejemplo, según cómo compre el cliente:

| Forma de comprar | Mercadona | Dia | Consum | Carrefour |
|---|---:|---:|---:|---:|
| Compra típica | **71,32 €** | 87,44 € | 93,35 € | 104,57 € |
| Marca blanca | **66,76 €** | 76,14 € | 77,11 € | 93,80 € |
| Lo más barato | **47,60 €** | 53,54 € | 51,84 € | 58,39 € |

Cuanto más busca el cliente lo barato, más se reduce la ventaja de Mercadona. Aquí también gana en marca blanca, al contrario que en el índice, porque se mide otra cosa: la cesta incluye 27 tipos de producto con cantidades concretas y, si una cadena tiene menos de tres productos de marca propia de un tipo, usa todas las marcas.

---

## 3. Recomendaciones

| # | Recomendación | Por qué | Prioridad |
|---|---|---|---|
| 1 | **Mantener la política de precios y comunicar la ventaja** | Una bajada general costaría margen sin cerrar ninguna brecha | Alta |
| 2 | **Revisar la marca propia frente a Dia y Consum** | Sus marcas blancas ya son más baratas en la mediana | Alta |
| 3 | **Ampliar surtido en siete categorías** | Cereales, bodega, conservas, azúcar y chocolate, aceite y especias, mascotas y bebé: la competencia ofrece entre 2 y 3 veces más productos | Media |
| 4 | **Ajustar cacao, café e infusiones** | Consum y Dia son más baratas | Media |
| 5 | **Vigilar los frescos frente a Dia** | Son compras frecuentes y la ventaja es mínima | Media |

---

## 4. El dashboard

Informe interactivo en Power BI, con botones de navegación y tooltips de detalle.

### Inicio

La pregunta del caso, las cifras del proyecto y el acceso a cada bloque. Es la captura del principio.

### Datos y metodología: ¿son fiables para comparar?

![Página Datos y metodología](images/2.png)

Cuántos productos se analizan, cuántos quedan sin clasificar y qué parte de los precios cambia en cada cadena.

Los tooltips amplían cada cifra. Este explica el 12,6 %: cuántos precios subieron o bajaron y cuántos productos entraron o salieron entre julio y septiembre.

![Tooltip con los cambios en la API de Mercadona](images/2.1.png)

### Precio: ¿es Mercadona más cara?

![Página Precio](images/3.png)

El índice de cada competidor, con filtros por cadena y unidad y detalle por categoría.

### Surtido y marca propia: ¿ofrece menos?

Número de productos por cadena y peso de la marca propia.

### Haz tu compra: ¿cuánto cuesta mi cesta?

![Página Haz tu compra](images/5.png)

Un simulador con 29 tipos de producto: se llena un carrito y se ve el ticket en cada cadena. Es un **visual propio de Power BI**, programado en TypeScript.

También calcula la compra repartida, con cada producto en la cadena donde es más barato. Eligiendo siempre lo más barato, recorrer las cuatro tiendas ahorra solo **1 €** frente a comprarlo todo en Mercadona.

![Compra repartida entre las cuatro cadenas](images/5.2.png)

### Eat&Go: lo que los datos no permiten decir

El caso incluía 100.000 compras simuladas para evaluar este servicio. El 70 % eran de productos de Dia y el reparto era uniforme, sin ningún patrón de consumo real. La conclusión es **no tomar decisiones con ese fichero**.

---

## 5. Cómo lo hicimos

```
Histórico + API y web scraping → Python (limpieza y categorías) → CSV en estrella → Power BI
```

### Obtención de datos

[`Notebook_WebScraping`](notebooks/Notebook_WebScraping.ipynb): `requests` para Mercadona, Carrefour y Consum, y `Selenium` con `BeautifulSoup` para Dia.

### Limpieza y análisis

[`eda_limpieza`](notebooks/eda_limpieza.ipynb): `pandas`, `numpy` y `matplotlib`. Se corrigieron **7.248 filas** de precio o unidad. Los principales problemas:

| Problema | Solución |
|---|---|
| Cada cadena usa sus propias categorías y no hay un código de producto (EAN) común | Asignar a cada producto una de las 26 categorías de Mercadona |
| Precios de granel multiplicados por 99 | Sustituirlos por el precio por kilo |
| Precios por litro o kilo etiquetados como «100 ml» o «100 g» | Corregir la unidad sin tocar el valor |
| Packs de Dia con la referencia de una sola unidad | Recalcularla sobre el pack completo |
| 160 errores sueltos que ninguna regla detectaba bien | Revisarlos a mano y guardarlos en `config/correcciones_precio.csv` |

**Categorías:** el modelo aprende de los nombres de los productos de Mercadona y se combina con reglas y revisión manual. En una muestra de 150 productos revisados a mano, el acierto fue del **96 % en Carrefour** y del **100 % en Dia y Consum**.

**Comparación:** se usa la mediana, que no se dispara con unos pocos productos muy caros, y solo se compara una cadena si tiene al menos 30 productos en la categoría.

### La cesta

[`cesta_compra`](notebooks/cesta_compra.ipynb): agrupa 1.386 artículos en 29 tipos de producto y calcula tres precios por tipo y cadena. Antes de guardar, comprueba que los precios coinciden con la tabla de origen; si algo falla, se detiene.

### Power BI

- **Modelo en estrella:** una tabla de precios con dimensiones de producto, supermercado y categoría.
- **Medidas DAX** que aplican las mismas reglas que el notebook y dan los mismos índices.
- **Visual personalizado** para el simulador, con el código en [`visual_cesta/codigo`](powerbi/visual_cesta/codigo).

---

## 6. Limitaciones

- **Se comparan categorías, no productos idénticos.** Sin un EAN común, el índice mide lo que cuesta lo típico de cada categoría y mezcla precio y surtido. No es un índice de inflación.
- **No hay datos de ventas.** No se puede ponderar por lo que más se compra ni confirmar por qué se van los clientes.
- **Los catálogos no son completos.** El de Carrefour es parcial y el de Dia no incluye droguería ni mascotas.
- **Las fechas no coinciden del todo.** Consum se descargó el 7 de octubre y se compara con los datos de septiembre de las demás.
- **No se separan las ofertas** del precio normal ni se compara por zonas.
- **La marca propia de Carrefour y Dia se reconoce por el nombre,** así que puede faltar algún producto.
- **Aceite, especias y salsas por kilo** no se usa para sacar conclusiones, porque cada cadena vende ahí productos muy distintos.

Es un trabajo académico, sin relación con las empresas analizadas.

---

## 7. Estructura del repositorio

```
proyecto-jupiter/
├── config/                          # Categorías, reglas y revisiones manuales
├── data/
│   ├── raw/                         # Datos de origen
│   │   └── scraping/                # Una carpeta por supermercado
│   └── final/                       # Tablas limpias para Power BI
├── notebooks/
│   ├── Notebook_WebScraping.ipynb   # Descarga de datos
│   ├── eda_limpieza.ipynb           # Limpieza, categorías y análisis
│   └── cesta_compra.ipynb           # Precios del simulador
├── powerbi/
│   ├── Informe_ejecutivo_Mercadona.pdf
│   └── visual_cesta/                # Visual propio y su código
├── images/                          # Capturas del dashboard
└── README.md
```

El histórico `data/raw/raw_data.csv` (1,3 GB) no está en el repositorio porque supera el tamaño que admite GitHub.

---

## 8. Cómo reproducirlo

**Ver los resultados:** lee el [informe ejecutivo](powerbi/Informe_ejecutivo_Mercadona.pdf) o mira las [capturas del dashboard](#4-el-dashboard). No hace falta ejecutar nada.

**Ejecutar los notebooks**, en Jupyter o Google Colab. Buscan solos la carpeta del proyecto e instalan las librerías que necesitan.

| Notebook | Qué necesita |
|---|---|
| `cesta_compra` | Solo los archivos del repositorio |
| `eda_limpieza` | Además, `raw_data.csv` en `data/raw/`. Vuelve a generar las tablas de `data/final/`; después hay que ejecutar `cesta_compra` |
| `Notebook_WebScraping` | Conexión a internet y, para Dia, Google Chrome. Es opcional: guarda los datos nuevos aparte y no cambia el análisis |

El scraping depende de cada web y puede dejar de funcionar. Carrefour lo bloquea desde el 28 de septiembre de 2026; el notebook avisa y continúa.

El archivo de Power BI (.pbix) no está incluido en el repositorio.

---

## 9. Equipo y autor

| Persona | Bloque del informe | Datos |
|---|---|---|
| **Marcos Guerrero** | Datos y metodología | Consum |
| Álvaro Rubio | Precio | Mercadona |
| Adriana Morchón | Surtido y marca propia | Dia |
| Jesús Morales | Cliente y recomendaciones | Carrefour |

Todo el equipo participó en la limpieza, el análisis y el dashboard.

**Marcos Guerrero Sánchez**: técnico de ensayos eléctricos en el sector energético, reorientando mi carrera hacia el análisis de datos. Máster en Data Analytics (PontIA Tech).

[LinkedIn](https://www.linkedin.com/in/marcos-guerrero-sanchez) · [Web / portfolio](https://marcosguerrero19.github.io/) · [Otros proyectos](https://github.com/Marcosguerrero19) · marcos.guerrero.data@gmail.com
