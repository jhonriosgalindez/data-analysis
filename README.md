# Documentación del Proyecto: Adquisición, Adecuación y Análisis de Base de Datos

## Descripción
Este proyecto contiene un proceso completo de limpieza y Análisis Exploratorio de Datos (EDA) utilizando el reconocido "Adult Dataset" del repositorio de Machine Learning de la Universidad de California, Irvine (UCI). El propósito principal de este cuaderno es adecuar los datos y extraer conclusiones de valor sobre la relación entre demografía (edad, raza), nivel académico y la capacidad de generar ganancias económicas en Estados Unidos.

## Tecnologías y Librerías Utilizadas
* **Python 3**: Lenguaje base del cuaderno.
* **Pandas**: Utilizado de manera intensiva para la ingesta, manipulación, limpieza y agrupación de datos.
* **Matplotlib (`pyplot`)**: Implementado para la generación de histogramas y gráficos de barras que facilitan la comprensión visual de las métricas.

## Fuente de Datos
Los datos se ingieren directamente desde el archivo `adult.data` alojado en el repositorio UCI. El conjunto consta inicialmente de 32,561 registros y 15 variables, abarcando características como: edad, sector laboral, peso muestral, educación, años de estudio, estado civil, ocupación, relación familiar, raza, sexo, ganancias/pérdidas de capital, horas trabajadas por semana y país de origen.

## Estructura del Análisis

### 1. Exploración Inicial y Adecuación de los Datos
* **Carga general:** Se asignan los nombres de las columnas y se genera una muestra con el método `.head()` para entender la información a procesar.
* **Limpieza de duplicados:** Tras observar el dataset completo, se ejecuta `df.drop_duplicates()`, reduciendo la muestra a 32,537 registros (eliminando un 0.074% de datos irrelevantes).
* **Manejo de Valores Faltantes (*Missing Values*):** Se detectan registros con el valor `"?"` en varias columnas que representan datos no válidos (aproximadamente un 7.41% del total). Estos valores se purgan de la muestra original.
* **Formateo de texto:** Se remueven espacios en blanco residuales dentro del set de datos mediante una función lambda (`x.strip()`) para asegurar un filtro preciso.

### 2. Análisis Demográfico (Edades)
* Se establecen métricas estadísticas clave de edad: el rango abarca desde los 17 hasta los 90 años, con una media de 38 años y una moda de 36. 
* A través de un histograma y cálculos porcentuales, se evidencia que el 70.43% de la base se encuentra en el rango menor o igual a 45 años.

### 3. Análisis Académico y Racial 
El enfoque se centra principalmente en la población de Estados Unidos para analizar discrepancias sociológicas:
* Del total de ciudadanos estudiados, se observa que el 16.8% cuenta con un grado profesional (*Bachelors*), mientras que apenas el 1.14% posee estudios de posgrado (*Masters* o *Doctorate*).
* Al comparar los accesos a la educación superior por raza, los datos muestran que el 17.53% de la población blanca alcanzó la educación universitaria, mientras que solo el 10.69% de la población negra logró el mismo nivel. Esto sustenta el contexto de desigualdad racial y de oportunidades que históricamente afecta a Estados Unidos.

### 4. Análisis Económico (Ganancia de Capital)
Se evalúa la correlación entre el grado académico y el retorno de capital económico (*capital_gain*):
* **Pregrado (*Bachelors*)**: Promedio de ganancias de 14,912.
* **Maestría (*Masters*)**: Promedio de ganancias de 15,893.
* **Doctorado (*Doctorate*)**: Promedio de ganancias de 29,638.
* **Distribución por rangos de edad:** Mediante una agrupación cruzada (`crosstab`) se demuestra que el grueso de la ganancia de capital en Estados Unidos está centralizado en personas de más de 36 años, y la formación de posgrado rinde estadísticamente el doble de capital que la de pregrado.

## Conclusiones Principales
1. **Calificación Académica en Adultos:** Cerca del 75% de las personas categorizadas entre 26 y 35 años poseen niveles de formación universitaria (pregrado o posgrado), mostrando a una población laboral joven altamente educada.
2. **Brecha de Riqueza y Formación:** Los ingresos económicos experimentan un salto sustancial con la obtención de un título de doctorado en comparación con cualquier otro nivel educativo.
3. **Calidad de Vida en la Vejez:** Toda la porción del grupo demográfico de edad más avanzada (66+ años) en este dataset refleja tener niveles de educación formal completos, lo cual influye directamente en su solidez económica y calidad de vida.
