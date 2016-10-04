
Android Studio genera algunos archivos de configuración que contienen información acerca de tu ambiente de trabajo local. Estos archivos ***no deben de ser incluidos*** en tu repositorio debido a que esta configuración cambia en cada ambiente de trabajo, por ejemplo, el archivo *local.properties*, contiene la ruta en la que se encuentra tu SDK de android, obviamente esta ruta cambia dependiendo de la computadora en la que estes trabajando, por ello este archivo no debe de ser incluido. Tampoco deberian de ser incluidos los archivos *iml, los archivos *.idea ni tampoco los archivos que se generan el la carpeta /build.

Los pasos a seguir para agregar un archivo *.gitignore* y eliminar estas configuraciones en caso de que las hayamos incluido son los siguientes:

1. Crea el archivo [.gitignore](https://git-scm.com/docs/gitignore) en la raiz de nuestro proyecto, su contenido debe ser el siguiente:

		*.iml
		*.idea
		.gradle
		/local.properties
		/.idea/workspace.xml
		/.idea/libraries
		.DS_Store
		/build
		/captures

2. Agrega el archivo .gitignore a nuestro control de versiones, para hacer esto escribe en tu consola lo siguiente:

		git add .gitignore

3. Empieza a eliminar los archivos innecesarios que fueron incluidos, por ejemplo, para eliminar los archivos *.idea*, escribe lo siguiente:

		git rm -r --cached .idea

4. Haz commit de tus cambios:
	
		git commit -m "Adding .gitignore file and removing local properties and configurations"
	
5. El ultimo paso es hacer [Push]() de tus cambios a tu repositorio origen:
	
		git push origin master
	
Listo! Si ya seguiste estos pasos correctamente, tu proyecto ahora se encuentra limpio de cualquier configuracion local innecesaria en tu control de versiones, estas configuraciones estaran creadas en tu workspace pero gracias al archivo .gitignore no seran agregadas de nuevo.

Puedes ver un ejemplo del resultado en el primer commit the Platzigram v2: [9cd238b](https://github.com/IsabelPalomar/Platzigram/commit/9cd238bff1438795a024b1fc9b94bba9aa5c3680)
	
Algunas referencias:	
* [.gitignore Android Studio] (http://stackoverflow.com/questions/16736856/what-should-be-in-my-gitignore-for-an-android-studio-project)
* [Removing .idea files](http://stackoverflow.com/questions/11124053/accidentally-committed-idea-directory-files-into-git)
	
	