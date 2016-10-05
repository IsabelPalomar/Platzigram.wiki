
Es importante que el proyecto que vamos subir a cualquier control de versiones se encuentre limpio de archivos temporales y de archivos de configuración locales. 
Si estas creando un proyecto desde cero, te recomendamos que sigas los siguientes 2 puntos para que de esta forma tu proyecto solo contenga los archivos necesarios en tu control de versiones:

## Limpia tu proyecto

Cuando se hace el build de un proyecto en Android Studio, se generan archivos temporales, generalmente se generan mas de 1000 archivos que no deberian de ser agregados a tu repositorio:

![Archivos temporales](https://lh3.googleusercontent.com/gQ8ljNK2lbaua5DCzSzffozgrfIuPX81lOt3cjhaBS70yEb2cOxjiV2U8vPqSVZHeJyV_LZ6e5TUGhbctmdRuGYm4J5rSX37BgDB0-1osGCVL8oeANA4q_AFVT7LO5Qymz4CxYai62zzY0t8HysqvOYXUxsiCBZ7wF84VsWfm6vvRs7XfxmerxTlM-f8NSeNNPlf8cVNJcDYGvkJG753EZl73raEMwvcf4E62OGvQw_PLPDA6_fYrXUDP9Cd5Qw_6UjulC15v4CCgEzz42gbIZhkDJhkfqatej-kxLnz3CoGl0jWcTzpaYJaw9dp6duCj5650y8sIci4YN8iXXcTWfHbp0KCO2NYUluhAVnvAIHRuKS-3OX-csEpzH5mqaAcnxEbruqZjlxzXQWGwFu6ENG9UAFqrMouXP6y6psar80JQinNO24wEtH7jcwnpBam5Q0ehGATzb7EvBaO477UXaOAeABdJEEM7PdIjYNAoR5hAJcGpB46MvZUKUHDy0YXMDlHW5xSSJ0Sl-ua8-bk8XKxiH7rPwvTwDm64KMQSkJwKPC8iaPpG8_PXzQxp7IMLb0sWaezK_x7hBDm3XHT0ByNuVwZduVoCwdFgdQ1lHWMyBvRtw=w384-h504-no)

Para limpiar tu build y reducir la cantidad de archivos generados por Android Studio sigue los siguientes pasos:

1.- Abre el panel de Gradle que se encuentra al lado derecho de Android Studio

2.- Selecciona app -> Tasks -> build -> clean

![Clean Project](https://lh3.googleusercontent.com/sYPrC1kEd2kvQnUzXUDoeGSA5DQtwe9-oiUkddQigz16vB3kBmxLp0gmLU9YUHukwc-MX2CVkrwdD2_d35V0jvJkKNWzQIdC9MLZ2GsD7QMFz0-IlpjzWrfEKDrrlmWkT1XNJndXan93vTy6RpOVWnCSiG32V5VhxCWKlvGpw_S_8B1ubxzv8ees7LlsBDEXYshWrEb8eSQQG4SOkVdn-6zl5f9FT_3RgM3IyGhjrJesKZHdaw3jiq7xVyvH9LM_Qh9qR2vvXrfT_gpBXFp0ieKlhN_z8jqnS74wRPF1gYmui9Z7H64VIL2GtNMROJa2gKS0s0aSVozpWGhm7fAPs-Lqku6DP55l6s8hbY8bpNAfc4CVQpJQtTYS5zGaOJpKSIzOiq4g8upn-8ddY28xFLyMV1M61DF2pRoeC3R5axEgXbJgH1rUrT7rWJNIAtlVhGFI2m6XSYVHSqkI6xXJXJE6hRNWfolGk2pcca_JHsNXlIIfAC9dPT5jnmZyMPvoCVkkJLzCPsSPv4_zWa1dO5M3q4AAOxALcy5BkWI0zMq4L8GFNLmXtZ5fH2buhu6iMUJUPBV_ugqrnWOcfD6heDS0QbQwnKrWOcdehueWOCqgtImRtQ=w619-h606-no)

3.- Haz doble en "clean" para ejecutar la tarea y verás lo siguiente en el panel inferior:

![Clean](https://lh3.googleusercontent.com/sJZj8XBKsybq_h2uTpffRkLfUPbQBRTVO1irDPFM932AhfxHDeWtsAtLPelhgQeFk8eqHrTWg-LZa58vPnddg6oR6-jcK3ygpj8T7gXjOsZ8Pg3leS29k4UAygqTMDFgpxTKRxsuP1oHNFQcAJCjiEAYVPX8ocQg-aWn6ksiHsitcqQOTG0sz9FoUnD98EyjXlTjQ14t853mf5Uuy603HZXbmtUQ60ezPnfN45EcdHU4Cq3TpYBUnQgdZi1DLZp6L_ilRwg4tfEjRIWlS9UL-8HrAZ3vnP3GmUaN4vNVhykACSRnnBRqYltxQ0rJiLvGqT5f5UMaAhs0p-KPqZJXiU6k-TIuAXATbDsma-jeZaMj3Rvbyb2MXb6TSb5c8VPDoWq4IX2QgUxOorTTwkxBVNnTvwdRHsd87zwCqJlEINcxNOPH-4gEnkzPuOkoBzyyRgYs1YhgUdH3NiNKftSOnaqRXs9x5JrHwNs5_RHImSqnpBea-4QAA3LhJ0HA05LDwnfR9tKoJmf1hUuo14yZeKe1fiyBsgfX9Lc1NGFDEjBa9eP0lbgmmHqiNyc4L9D4pbulFWQwBcpCYFALQokY5kvigEhlEjZ7y6c6rMnhdq7TKexKZw=w370-h297-no)

4.- Listo! Ahora tu proyecto esta limpio de archivos temporales, si aun tienes un archivo [*.gitignore*](https://git-scm.com/docs/gitignore) te recomiendo que sigas el siguiente paso de este tutorial, en caso contrario, tu proyecto esta listo para agregarlo a cualquier control de versiones que estes utilizando.

![Result](https://lh3.googleusercontent.com/htaWAOERtPVzO7Cg_1roAsNOLYMaeYgHMkKtdXlfgenzHhMT7u5VF8wIAsdDfzUYv5-qtG5NDVzGzOMYq8obwMpqQgjf2T1M-eWYFiKv8be7D86JUF6HwtX9znNutOxJ2dJE7aS2GOaAmk7yLsMb9-EwNmsY58El67yuwA_DniYkhl3D4xkaUxZ2rrGrRkqwzVfx4mi3ROOYg9R6zyoCT0lDMxzK7-rhyj903j0aq9PosAYx80-wyXBi-m0uAOTBKuZ1hfkkHRr7Lg6ow980acfQn7hi4gG5gmcbJ7OQOiozH5bULQu991a9yUymx5RzLC4pSBO6e3gUwAAFXu64qAUEcZKReQWEPWS2RLSlfkrDHic18jAZD8rIDRPjl6MWDCv4RMw-u0jXvJ-dgrbM8uIMUr2qfI2SDZqEBZUTjGHGcI3Ok0grmZoG3OtjgBOsvFCrxvBXp-dKaogEC7SUVwob1wAy9f3JgdhkEQCVBjJY-8KPLEX-WamN6bj_rkJYTfTcc9DV6shzZR8MIF5RrVI9wSj7BwyZ_HCoOkXv1wZlgWC759V--s7vV_0cZjFCJK4jhTXbZK7b9XFDZ2t3_rzQ_ecOgLLxpfFNqAyBY8e4c6MBAg=w389-h511-no)

## Agrega un archivo .gitignore 

Un archivo .gitignore contiene la definicion de los tipos de archivos que seran ignorados por el control de versiones. Las nuevas versiones de Android Studio crean un archivo .gitignore automaticamente, en caso de que este archivo no haya sido creado por Android Studio, la recomendacion es que tu lo crees manualmente y asi evitar subir archivos innecesarios a tu control de versiones. En nuestros proyectos el archivo .gitignore deberia de estar en la raiz de nuestro proyecto e incluir lo siguiente:

	*.iml
	*.idea
	.gradle
	/local.properties
	/.idea/workspace.xml
	/.idea/libraries
	.DS_Store
	/build
	/captures
	
### Si aun no haz iniciado tu repositorio y estas usando git y github sigue los siguientes pasos:

1. Crea un nuevo repositorio

	    git init

2. Agrega los archivos que seran incluidos en tu repositorio
 
	    git add *
	
3. Haz commit

	    git commit -m "first commit"

4. Agrega un repositorio remoto (al cual estaras enviando tus cambios locales)

	    git remote add origin https://github.com/IsabelPalomar/test.git
	
5. Haz push de tus cambios

	    git push -u origin master

6.- Listo! Ahora ya tienes tu configuracion de control de versiones correcta y ademas solo subiste los archivos necesarios. 


### Si ya iniciaste tu repositorio de git previamente, solo necesitarias realizar lo siguiente:

1. Agrega el archivo .gitignore a nuestro control de versiones, en la consola escribe lo siguiente:

	    git add .gitignore
	    git commit -m "Adding .gitignore file and removing local properties and configurations"
	
2. El siguiente y ultimo paso es hacer [*push*](https://git-scm.com/docs/git-push) de tus cambios a tu repositorio origen:
	
	    git push origin master
