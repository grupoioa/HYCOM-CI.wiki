La ruta principal del operativo es 
/LUSTRE/OPERATIVO/OPERATIVO2/modelos/HYCOM

La ruta para códigos para ejecución del modelo es:
/LUSTRE/OPERATIVO/OPERATIVO2/modelos/HYCOM/expt_00.0 

Para generar los datos nest (fronteras), mismo archivo que sirve para generar el restart. 
En esta carpeta se guardan los ab nest (fronteras):
/LUSTRE/OPERATIVO/OPERATIVO2/modelos/HYCOM/nest

Dentro de la carpeta nest está la carpeta script que contiene el script que se usa para generar los archivos nest, este código toma los datos globales diarios, la malla (regional.grid.ab) y la batimetría (regional.depth.ab) para interpolar a la malla del modelo del GoM.
/LUSTRE/OPERATIVO/OPERATIVO2/modelos/HYCOM/nest/subregion_glb2gom.com

Para generar y guardar los restart necesarios para correr el modelo existe la siguiente carpeta.
/LUSTRE/OPERATIVO/OPERATIVO2/modelos/HYCOM/restart

Dentro de esta se encuentra la carpeta script, en ella se tiene el archivo que genera los restart: arch2res.com Este depende de los datos de recorte que se encuentran en nest. Los archivos regional depth y regional grid ab
/LUSTRE/OPERATIVO/OPERATIVO2/modelos/HYCOM/restart/script/arch2res.com
