
Es importante que el proyecto que vamos subir a cualquier control de versiones este limpio de archivos temporales y de archivos de configuración locales. 
Si estas creando un proyecto desde cero, te recomendamos que sigas los siguientes 2 puntos para que de esta forma tu proyecto solo contenga los archivos necesarios en tu control de versiones:

## Limpia tu proyecto

Cuando se hace el build de cualquier proyecto en Android Studio, se generan archivos temporales, generalmente se generan mas de 1000 archivos que no deberian de ser agregados a tu repositorio:


Para limpiar tu build y reducir la cantidad de archivos generados por Android Studio es la siguiente:

1. Abre el panel de Gradle que se encuentra al lado derecho de Android Studio

2. Selecciona app -> Tasks -> build -> clean

3. Haz doble en "clean" para ejecutar la tarea.

4. Listo! Ahora tu proyecto esta limpio de archivos temporales, si aun tienes un archivo .gitignore te recomiendo que sigas el siguiente paso de este tutorial, en caso contrario, tu proyecto esta listo para agregarlo a cualquier control de versiones que estes utilizando.

## Agrega .gitignore


