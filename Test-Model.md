# Dividir Modelo

Dividir información utilizada para el entrenamiento (_nlu.md_) en dos conjuntos:
* Training set
* Test set

Para ello, ejecutar el comando

`rasa data split nlu`

Este comando creará una carpeta con el nombre _train_test_split_ y, dentro de la misma, dos archivos
* _training_data.md_
* _test_data.md_


# Entrenar Modelo utilizando el Training set

Renombrar el archivo _training_data.md_ como _nlu.md_ y, con el mismo, reemplazar temporalmente el archivo original _nlu.md_ ubicado en la carpeta _data_ (realizar un backup previo del archivo original **fuera de la carpeta _data_**).

Una vez hecho el reemplazo, entrenar el modelo utilizando el comando

`rasa train --augmentation 0`


# Probar el Modelo generado utilizando el Test set

Poceder a probar el modelo utilizando el comando

`rasa test nlu -u train_test_split/test_data.md --model models/{nombre del modelo}.tar.gz`

donde _{nombre del modelo}.tar.gz_ **es el modelo generado al finalizar el entrenamiento utilizando el Training set**.

Este comando creará una carpeta con el nombre _results_ y, dentro de la misma, varios archivos de reportes y resultados.
En particular, uno de los archivos generados (_confmat.png_) es una imagen de la **matriz de confianza del modelo**.


# En relación a:
