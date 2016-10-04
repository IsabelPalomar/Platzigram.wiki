Para iniciar con el proyecto no necesitas descargar el archivo .zip de la aplicación,  si aun no tienes tu proyecto de Platzigram, lo recomendable es hacer [fork](https://guides.github.com/activities/forking/) de la primera versión que esta disponible en la cuenta de [@anncode1](https://github.com/anncode1/Platzigram).

![Fork Platzigram](https://lh3.googleusercontent.com/7lmtu8-4iVpt_8mkPhIjf2BZ38dqcAgzYBuBY6L5ulXFziljHACScmJ0lQIBxSyZr9LXuuswtTpUB5fdoN21ibgEiNtevowhMSLEzPeiWKu6Roh2iFMLgl05hl8EEc6pluJQxVzj3_w-uqEXaZo9ObxtQbTMaaFSPjRTrElCRLSLoA752iNdFe84kefUqJ39ICQ-REfW5aeqYC0JB5cm9kBouCurIBJk3B-9mLB5RGjmgxLYxeLesOZ1AUzrde7pA8RUdPmlWx3mZrMLEX25jUxFYzh-FsBNBWHyq4H4gNaUer81ynO50hY9NFOH_YEQYde96CG4GM0M4XolC0bd_8N48w1ib_d7oHucovY64l3YjGudGRbuznDons8gCy0eBiZrCNLO0f1k6wzPc_VJvQMzhdew-GTzEeToXrQjAnFRhYR-ZrS2f4LDNP_ugNiFsaABMFLmrF-q1VBHXnmVHHN9TOcQYI0igul3EG4-u3zedi6V7VqxItYK3O0A24-hEzzO7qLMSqUMmm75cbkk3GJBEN65NPgQY4xvMVGsxwq00ggsljCpmWJrvscIyojX8ncpFnpYFA6RJCOTku9Lj3Xya7CajkJm43DPf7lmmvKM32ayBA=w1079-h128-no)

Despues de realizar el fork, github crea un proyecto en tu repositorio el cual tendra un url único que podras utilizar para clonar tu proyecto, puedes consultar los pasos para hacer checkout desde Android Studio en el siguiente link:

* [Checkout desde Android Studio](https://github.com/IsabelPalomar/Platzigram/wiki/Checkout-desde-Android-Studio)

## Configuración inicial recomendada

Android Studio genera ciertos archivos que no deberian de ser agregados al control de versiones ya que estos contienen configuraciones locales, algunos ejemplos son los archivos *.idea* y el archivo *local.properties*, incluso, si abres el archivo local.properties puedes ver el siguiente mensaje:


![local.properties](https://lh3.googleusercontent.com/CwT9THSmBMujfNxyXqom3yp1bLPRoJy6kpc4a1vVilvQGHNaQyULoDTsxMpR3GJf_mLogzuabJfNY_oLUPYvl25iYQvfUJCsBBietMtzzMLBG-Z-epnGVCxqEk9raHc_9MEORKV3Whrv8nbZQIGMTyXKcYeyYkga9jGTrmBRrIl1mknQo4iCir5y1QnyUl41mI0KYNh0AVllyeIhjSTmZ2nCtpPCmoZoxCI1Zxo9KhNCN1MX2ahuP2IkSPeE60k5rqwesuXsk8YlYVgIMOzI_gjCi3gsUGx8bWzo70mQQsq0js1xVV9D2Zx3aFc1bg0GmmMr0uLzmKk7mM5H4cY6pUAfMcLpfJ46Q23200fhs28LBGccXeJRRVv0RJhtOBpcxEhXFMHnLpohSmsX5YQoj7YAiOeY558Iy7NOLSO90BdpkXZDF3eWfLMEFk7eNC--sATZSZrtpEI55jdSWnZ2FdOBa8JWezue33va90NHC1m8kwncFtoOpd_SXx_9q6uGeneu7DWYp_gn2OjoPc1P7-WoMET8UmSncfQnRRv_1MLwoRfT4D_jsenoKcVo-zbEKErzKCurG5pNfJygmbqvNCk0TVF_AIzOr_DWJwyogy-V_CFWcg=w496-h183-no)

Las nuevas versiones de Android studio agregan automaticamente a nuestros proyectos un archivo de tipo *.gitignore*, un archivo [*.gitignore*](https://git-scm.com/docs/gitignore) contiene la definicion de los tipos de archivos que seran ignorados por el control de versiones. En nuestros proyectos el archivo .gitignore deberia de estar en la raiz de nuestro proyecto e incluir lo siguiente:

    *.iml
    .gradle
    /local.properties
    /.idea/workspace.xml
    /.idea/libraries
    .DS_Store
    /build
    /captures

Si tu proyecto de Platzigram contienen alguno de estos archivos en tu control de versiones, te recomiendo que sigas los pasos que se mencionan en:

* [Removiendo los archivos las propiedades y archivos de configuración locales en un proyecto existente](https://github.com/IsabelPalomar/Platzigram/wiki/Removiendo-los-archivos-las-propiedades-y-archivos-de-configuraci%C3%B3n-locales-en-un-proyecto-existente).

En caso de que estes creando un proyecto desde cero, revisa los tips descritos en:

* [Prepara tu nuevo proyecto para agregarlo a un control de versiones.](https://github.com/IsabelPalomar/Platzigram/wiki/Prepara-tu-nuevo-proyecto-para-agregarlo-a-un-control-de-versiones)


