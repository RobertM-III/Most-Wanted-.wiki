Esta semana como grupo, continuamos con las tareas establecidas la semana pasada, siendo estas:
* Diego: redacción de código y finiquito a la base de datos
* Max: aumentación de imágenes  y redacción de código
* Robert: aumentación de imágenes y redacción de la transformación 

Así, esta semana, fuimos capaces de completar estas tareas satisfactoriamente, teniendo ahora los códigos para la base de datos y la aumentación de esta misma. Entrando en detalle, los siguientes codigos:

* create_train.py:
- Ahora introduce en fondos aleatorios entre uno, dos o tres patitos, cumpliendo ciertos requisitos, con tal de que un pato no tape en su totalidad a otro (Se permite que hayan unos encima de otros con tal que al entrenar YOLOv5, este sea capaz de detectar patitos a la mitad o cosas por el estilo)
- Ahora también se tiene que este código recorre dos veces la base de datos de patitos sin borde aumentando así la cantidad de patitos totales en fondos
- Por ultimo, esta crea los labels que irán asociados a cada imagen al momento del entrenamiento de YOLOv5. 

* augmentations.py:
- Se redactó y dejó funcional 
- Código que recorre los patitos en los fondos y los labels, y los modifica para un set de 12 transformaciones posibles, de las cuales toma entre 1 y 3 de forma aleatoria, se cumple en ello que estas transformaciones tienen 100% de probabilidad, así, se asegura que las imágenes transformadas tengan al menos 1 transformación y no excedan la cantidad que pueda generar imágenes exageradamente aumentadas
- Los labels alterados son creados a partir de los labels originales y los módifica de ser necesario guardandolos luego en un nuevo archivo de extensión .txt de igual nombre que la imagen aumentada.

* Get_background_size_change.py:
- Se redactó y dejó funcional
- Código que genera nuevos fondos a partir de los fondos ya obtenidos, obteniendo una porción de estos de 400x400 pixeles, con tal de tener imagenes en las cuales los patitos más pequeños puedan entrar, logrando que dadas las condiciones en create_train.py, al ejecutar el mencionado código este no quede en un while para siempre buscando un fondo que cumpla con el tamaño del pato (no ser mayor a 10 veces su ancho o su alto).

Esta semana se da comienzo al estudio más profundo de YOLOv5 para ver que cambios son necesarios y a su implementación.
