### Escenarios

La estrategia **Pool A-priori** se usó para la generación de datos para 20 escenarios de prueba de la funcionalidad "Editar título y descripción en Configuración General" y para 10 escenarios de prueba de la funcionalidad "Editar Lenguaje en Configuración General".

### Generación de datos con Mockaroo

La generación de datos para cada uno de los escenarios se llevó a cabo usando la herramienta Mockaroo. 

Para la generación de datos para los 20 escenarios de "Editar título y descripción en Configuración General" se crearon 3 campos en Mockaroo como se puede observar en la siguiente imagen:

![image](https://user-images.githubusercontent.com/78829003/119239294-c2142080-bb0d-11eb-9305-c52204790f29.png)

Para los campos siteTitle y siteDescription se seleccionó un tipo de dato tipo **words** para los cuales se seleccionó una generación de mínimo una palabra y máximo 30 o 50 respectivamente. Igualmente, se decidió que de los 20 casos generados, el 20% de entradas para siteTitle y el 30% de entradas de siteDescription estuvieran en blanco. Estas condiciones de generación de datos, se escogieron para poder probar los escenarios con cadenas de texto vacías, con cadenas de caracteres muy cortas y con cadenas de caracteres muy largas y con cadenas de texto acordes en longitud para cada uno de los campos:

siteTitle: como mínimo 3 caracteres y como máximo 150 ( 3 <= longitud <= 150)
siteDescription: como mínimo 5 caracteres y como máximo 200 ( 5 <= longitud <= 200)

Para la generación de datos para los 10 escenarios de "Editar Lenguaje en Configuración General" se crearon 2 campos en Mockaroo:
![image](https://user-images.githubusercontent.com/78829003/119239416-7ada5f80-bb0e-11eb-8ee2-2caf76e34f0f.png)

Para el campo language, se seleccionó el tipo de dato **character sequence** usando una cadena de 6 veces el signo $, lo cual genera por cada $ un dígito aleatorio o una letra en minúscula. Igualmente, se estableció que el 20% de entradas generadas estuvieran en blanco. Estas condiciones de generación de datos, se escogieron para poder probar escenarios con cadenas de texto vacías y cadenas de texto alfanuméricas.

### Formato de archivos de datos

Ambos archivos de datos se generaron en formato JSON y se guardaron en la carpeta **data** que se encuentra dentro de la carpeta **cypress**. Posteriormente fueron importados en el archivo **manage-general-settings.spec.js**.

### Oráculos

Para los escenarios de "Editar título y descripción en Configuración General" se usaron las siguientes validaciones:

![image](https://user-images.githubusercontent.com/78829003/119240095-461cd700-bb13-11eb-8f25-19f1629c00dc.png)

En verde se señalan los escenarios que se espera que pasen y en rojo los escenarios que se espera que fallen.

Para los escenarios de "Editar Lenguaje en Configuración General" se usaron las siguientes validaciones:

![image](https://user-images.githubusercontent.com/78829003/119240113-6351a580-bb13-11eb-98d9-d7fa299a77cc.png)

En verde se señalan los escenarios que se espera que pasen y en rojo los escenarios que se espera que fallen.




