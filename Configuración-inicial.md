1.- Agregar .gitignore

	*.iml
	*.idea
	.gradle
	/local.properties
	/.idea/workspace.xml
	/.idea/libraries
	.DS_Store
	/build
	/captures


2.- Agregarlo al repositorio

	git add .gitignore

3. Eliminar los archivos innecesarios	

	git rm -r --cached .idea
	git rm -r --cached *.iml
	git rm -r --cached .gradle
	git rm -r --cached local.properties
	git rm -r --cached build

4.- Commit
	
	git commit -m "Adding .gitignore file and removing local properties and configurations"
	
5.- Push to master
	
	git push origin master
	
	
	-------------------------------------------------------------------------
	
	cls
	
	http://stackoverflow.com/questions/16736856/what-should-be-in-my-gitignore-for-an-android-studio-project
	http://stackoverflow.com/questions/11124053/accidentally-committed-idea-directory-files-into-git
	
	