# ¿Quién llega a la tarima? Brecha de género en la contratación pública de artistas en Colombia (SECOP II, 2026)

**Autora:** Juliana Sofía Gómez H. · Ciencia de datos sociales y género
**Fecha de corte de los datos:** 17 de diciembre de 2026
**Herramientas:** Python (pandas, scipy)

---

## Resumen

En la contratación pública colombiana, las mujeres son mayoría: firman el **56 %** de los contratos que el Estado hace con personas naturales. En el arte la proporción se invierte. En 2026, solo el **40 %** de los contratos públicos de arte fueron para mujeres, y ellas recibieron el **42 %** del dinero. La diferencia es de 16 puntos y es estadísticamente significativa.

Las mujeres que sí consiguen un contrato de arte no ganan menos por contrato. Comparadas con los hombres, más de ellas entran como profesionales. **La brecha está en el acceso, no en el pago.**

---

## Pregunta de investigación

¿Las mujeres acceden a la contratación pública de arte en la misma proporción que al resto de la contratación pública con personas naturales? Y cuando acceden, ¿en qué condiciones lo hacen (valor, duración, tipo de contrato)?

El punto de partida es una observación personal: en eventos culturales como el Aguinaldo Boyacense, muy pocas mujeres suben a la tarima. Este análisis revisa si ese patrón aparece también en los datos públicos de contratación.

---

## Datos

| | |
|---|---|
| **Fuente** | [SECOP II – Contratos Electrónicos](https://www.datos.gov.co/Gastos-Gubernamentales/SECOP-II-Contratos-Electr-nicos/jbjy-vk9h), Datos Abiertos Colombia |
| **Filtros de descarga** | Fecha de firma en 2026; tipo de documento del proveedor: cédula de ciudadanía |
| **Registros descargados** | 903.711 contratos |
| **Unidad de análisis** | Contrato (y, como verificación, persona única según número de documento) |

SECOP II es la plataforma transaccional de contratación pública de Colombia. Este análisis cubre únicamente contratos **directos con personas naturales** registrados en SECOP II.

---

## Metodología

### 1. Limpieza

- **Lectura del archivo.** Un registro tenía una comilla mal cerrada, lo que rompía la lectura estándar. Se escribió un lector tolerante que reconstruye cada registro (los objetos de contrato tienen saltos de línea internos) y descarta solo las líneas dañadas.
- **Valores y fechas.** El valor se convirtió a número y las fechas a formato fecha. La duración se calculó en días como la diferencia entre la fecha de inicio y la de fin.
- **Duplicados.** Se eliminaron por ID de contrato.
- **Valores imposibles.** Se excluyeron 35 contratos de más de 5.000 millones de pesos con una persona natural; uno de ellos reportaba 577 billones. Se trata de errores de digitación.

### 2. Personas naturales

Aunque la descarga se filtró por cédula, algunas empresas, consorcios y uniones temporales aparecen registradas con la cédula de su representante legal. Se identificaron por palabras en el nombre (S.A.S., Ltda., Fundación, Corporación, Consorcio, Unión Temporal, etc.) y se excluyeron **3.407 registros** (74 de ellos en arte).

### 3. ¿Qué es un contrato de arte?

Se buscaron palabras clave en el objeto del contrato, sin tildes y en minúsculas, con dos definiciones:

- **Arte estricto (definición principal):** artista, música, músico, danza, teatro, circo, pintura, escultura, mural, artes plásticas/escénicas/visuales, literatura, coro, banda musical, escuela de música, instrumentos musicales, concierto, cinematografía, clown, títeres.
- **Cultura amplia (comparación):** suma términos como cultural, arte, audiovisual, fotografía, festival y patrimonio cultural.

Se excluyeron los falsos positivos de deporte y actividad física: patinaje o gimnasia artística, actividad física "musicalizada", bailoterapia, etc. La primera versión del filtro incluía la palabra "instrumento", que atrapaba miles de contratos de "instrumentos de planificación" o "instrumentos jurídicos", y se corrigió. Al final quedaron **15.761 contratos de arte**. La revisión manual de muestras aleatorias ayudó a afinar las palabras.

### 4. Género

Se combinaron dos fuentes:

1. **Género declarado.** Desde 2020, SECOP II pide a cada proveedor declarar su género al registrarse (Hombre, Mujer, Otro, No binario). Este dato está en la columna *Género Representante Legal* y cubre el **84,6 %** de los contratos.
2. **Género estimado por el nombre.** Se usó para el **14,1 %** sin dato declarado ("No Definido"), con dos pasos:
   - un diccionario de nombres comunes en Colombia;
   - una regla de terminación (-a → mujer; -o, -on, -er → hombre, con excepciones como Rocío, Consuelo o Jennifer). Esta regla solo se aplicó a palabras que, según la posición en que aparecen en cientos de miles de nombres, funcionan como nombre de pila y no como apellido. Así se evita, por ejemplo, clasificar el apellido "García" como nombre de mujer.

Solo el 1,4 % quedó sin dato.

**Validación:** en los contratos que tienen ambos datos, el género estimado por el nombre coincide con el declarado en el **97,7 %** de los casos (99,2 % para hombres y 96,4 % para mujeres).

La estimación por nombre es una aproximación binaria. El dato declarado permite registrar la categoría "Otro". En arte hay 23 personas en esa categoría, demasiado pocas para calcular proporciones, pero se reportan.

### 5. Pruebas estadísticas

- Intervalos de confianza del 95 % para cada proporción.
- Prueba z de diferencia de dos proporciones (arte vs. resto).
- Prueba de Mann-Whitney para comparar el valor de los contratos entre mujeres y hombres en arte.

Como los datos cubren prácticamente todos los contratos de 2026, el riesgo principal no es el azar sino la medición. Por eso se verificaron la clasificación de género, la definición de arte y la unidad de análisis.

---

## Resultados

### Panorama de la contratación pública de arte (2026)

| Indicador | Valor |
|---|---|
| Contratos de arte con personas naturales | 15.761 (1,8 % de los 900.121 contratos con personas) |
| Dinero en contratos de arte | $359.200 millones (1,4 % del total) |
| Personas únicas contratadas en arte | 10.969 |
| Valor mensual mediano | $3,1 millones (unos $4,2 millones en el resto) |
| Duración mediana | 150 días |

### Brecha de género

| | % mujeres | IC 95 % | n |
|---|---|---|---|
| **Arte** | **40,1 %** | 39,3 % – 40,8 % | 15.568 |
| **Resto de contratos** | **56,0 %** | 55,9 % – 56,1 % | 871.537 |

- **Diferencia:** −15,9 puntos porcentuales (p < 0,001).
- **Dinero:** las mujeres reciben el **41,9 %** del dinero de los contratos de arte.
- **Robustez:** con el género estimado solo por el nombre, el resultado es casi igual (38 % vs. 54 %). Contando personas únicas en vez de contratos, también se mantiene (40 % vs. 54 %).

### Condiciones de quienes acceden *(género estimado por nombre)*

| Tipo de contrato en arte | % de contratos de mujeres | % de contratos de hombres | Valor mediano mujeres | Valor mediano hombres |
|---|---|---|---|---|
| Profesional | 46,5 % | 34,3 % | $24,0 M | $22,5 M |
| Apoyo a la gestión | 29,5 % | 35,6 % | $12,8 M | $13,0 M |

Dentro de cada tipo de contrato los valores son parecidos. La mediana general de las mujeres en arte es algo mayor porque una proporción más alta de ellas entra como profesional. **No se encontró una brecha de pago por contrato, sino de acceso.** El tipo de contrato se identificó por palabras en el objeto, así que es aproximado.

### Diferencias territoriales *(género estimado por nombre)*

Los departamentos (de la entidad contratante) con menor participación de mujeres en contratos de arte, entre los que tienen al menos 100 contratos, fueron Cesar (11 %), Amazonas (22 %), Casanare (22 %) y Caldas (24 %). Bogotá se acerca a la paridad (50 %). Las cifras de departamentos con pocos contratos tienen márgenes de error de ±4 a ±8 puntos.

---

## Limitaciones

- **Solo contratos directos con personas.** Muchas artistas trabajan a través de operadores, fundaciones o empresas que contratan con el Estado, y esos vínculos no aparecen aquí. Tampoco se incluyen SECOP I ni otras plataformas.
- **La definición de arte depende de palabras clave.** Puede dejar por fuera contratos con objetos poco descriptivos e incluir algunos falsos positivos.
- **Género.** El dato declarado es autorreportado y no cubre a todas las personas. La estimación por nombre es binaria y puede fallar con nombres poco comunes o de uso mixto.
- **Descriptivo, no causal.** Los datos muestran una brecha, pero no explican por qué ocurre: discriminación, redes de contratación, quién se presenta a las convocatorias, formación exigida u otros factores.
- **Departamento.** Corresponde a la entidad que contrata, no al lugar de residencia de la artista.

---

## Cómo reproducir el análisis

```
├── secop_limpieza.py        # limpieza, clasificación de arte y género, exploración
├── README.md                # este documento
└── datos/                   # (no incluido) descargar desde datos.gov.co
```

1. Descarga *SECOP II – Contratos Electrónicos* desde datos.gov.co, filtrando por fecha de firma (2026) y tipo de documento del proveedor (cédula de ciudadanía), en formato CSV.
2. Instala las dependencias: `pip install pandas scipy`.
3. En la sección 0 de `secop_limpieza.py`, cambia `RUTA_ARCHIVO` por la ruta de tu archivo.
4. Ejecuta `python secop_limpieza.py` o corre el script en Jupyter.

El script genera `secop_limpio.csv`, `secop_arte.csv` y `nombres_por_clasificar.csv` (los nombres que no se pudieron clasificar, para revisión manual).

---

## Licencia y uso

Los datos son públicos (Datos Abiertos Colombia). El código se publica bajo licencia MIT. Si usas este análisis, por favor cita la fuente:

> Gómez Hernández, J (2026). *¿Quién llega a la tarima? Brecha de género en la contratación pública de artistas en Colombia.* 
