# HYCOM-IOA

Es una implementación del modelo HYCOM hecha por el grupo IOA que genera un pronóstico de corrientes para el Golfo de México.
Utiliza datos del modelo HYCOM global del consorcio como condiciones iniciales y de frontera.
Además utiliza - datos del WRF-IOA como forzamiento de viento.

## Datos de condiciones iniciales y de Frontera 
Se utiliza el experimento xxx del consorcio que se descarga del siguiente sitio 
[https://data.hycom.org/datasets/](https://data.hycom.org/datasets/)

se utilizan las variables ...

## Forzamientos 
Se utilizan las variables... del WRF-IOA version X

## Batimetria 
Se utiliza la batimetria... 

## Salidas

se genera un pronóstico a 5 dias con las variables... en archivos netCDF 

## Rutas del operativo

La ruta principal del operativo es /LUSTRE/OPERATIVO/OPERATIVO2/modelos/HYCOM

La ruta para códigos para ejecución del modelo es: /LUSTRE/OPERATIVO/OPERATIVO2/modelos/HYCOM/expt_00.0

Para generar los datos nest (fronteras), mismo archivo que sirve para generar el restart. En esta carpeta se guardan los ab nest (fronteras): /LUSTRE/OPERATIVO/OPERATIVO2/modelos/HYCOM/nest

Dentro de la carpeta nest está la carpeta script que contiene el script que se usa para generar los archivos nest, este código toma los datos globales diarios, la malla (regional.grid.ab) y la batimetría (regional.depth.ab) para interpolar a la malla del modelo del GoM. /LUSTRE/OPERATIVO/OPERATIVO2/modelos/HYCOM/nest/subregion_glb2gom.com

Para generar y guardar los restart necesarios para correr el modelo existe la siguiente carpeta. /LUSTRE/OPERATIVO/OPERATIVO2/modelos/HYCOM/restart

Dentro de esta se encuentra la carpeta script, en ella se tiene el archivo que genera los restart: arch2res.com Este depende de los datos de recorte que se encuentran en nest. Los archivos regional depth y regional grid ab /LUSTRE/OPERATIVO/OPERATIVO2/modelos/HYCOM/restart/script/arch2res.com
