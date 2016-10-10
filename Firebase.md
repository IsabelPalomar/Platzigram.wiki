[Firebase](https://firebase.google.com/) es una plataforma de backend para construir aplicaciones móviles y web, se encarga del manejo de la infraestructura permitiendo que el desarrollador se enfoque en otros aspectos de la aplicación.

Firebase inició como una Base de datos de tiempo real, pero en el evento de Google I/O 2016 fueron presentadas sus nuevas características:

![Firebase](https://lh3.googleusercontent.com/Vx20eRD1NxPT3-MIfUa4_mrhhTwFF8rdOb8FNpnaF0z000QoPuzEDLBDqou5Xj0RadS70vNiFDTdwYcBMIAyD5GWfGaz0cr6wOlTMxsrOMOvbG0Z4-6cJBucIq4hAJpFNzD3HQxLtI-BIIxerOT3tVLTCVUOWq63Hukny9MKyGT9Cwv1DOr0dkI4PWfsSSrYK9xMXpidEpTVIZNP_TV1SAEjEoP7INBPETfdULskc4jcWVdGIttbd086BGEAsAppw9WuACySnMm9ukYMY0PL9KEHJz5P_Bph54Dyh2vEwnXbQ2MNg_wPrPYlQPR0iFq4HG3G93CTHSOXBR9IiiY0P-WnZjrcYZJoqoYzua-JD1UkVNt4KSjDBXAjnfv0UlBklHBmX5S2rZ6cOwE8YojsI7jjiinrmPcAsc0viu9U-3UH1iz6rS9dR2r6a8Cf4KMYNkaAQsEBvhcZBOSKidKBgzQlGNBX2sw5hKP0d7bAM_xhyzwy386c1MVANd3kEZ7ea0tkxOES5uQh6a4mHBBEwdZPCgu1YG5r9fSoTPCL-xXPkPOnyLynmwE4gouopMB5rvineQ8EgD2MpFBpjXH0tgsn6y1zxjmDA06FOo6zoGAhfQ7Lyw=w888-h500-no)

En Platzigram vamos a hacer uso de 3 de estas características:

* [Storage](https://firebase.google.com/docs/storage/): Nos permite almacena y recuperar contenido generado por el usuario, como imágenes, audio y video, directamente desde el SDK del cliente de Firebase. En platzigram utilizaremos esta característica para guardar las imágenes de los usuarios.
* [Authentication](https://firebase.google.com/docs/auth/): Con esta característica puedes implementar un sistema de autenticación completo que admita correo electrónico y contraseña, Facebook, Twitter, GitHub, Google Sign-In o tu propio sistema de autenticación personalizado. En platzigram utilizaremos esta característica para que el usuario tenga la opción de hacer login con Facebook o bien con un usuario y contraseña si así lo decide.
* [Realtime Database](https://firebase.google.com/docs/database/): Es una base de datos NoSQL alojada en la nube. Los datos se almacenan en formato JSON que se sincronizan en milisegundos en todos los dispositivos conectados y están disponibles incluso cuando tu app pierde la conexión. En platzigram vamos a guardar cada uno de los post utilizando esta característica.

Nuestra próxima funcionalidad a implementar en nuestra aplicación es "Crear un post", pero para ello necesitamos obtener el email del usuario que esta creando el post, por lo tanto antes de guardar el post tenemos que agregar autenticación de usuarios para posteriormente poder almacenar toda la información que necesitemos, los temas que veremos aquí serán:

     * Configurando Firebase para usarlo en nuestra aplicacion
     * Autenticación con E-mail
     * Autenticación con Facebook 
     * Implementando Facebook con Firebase
     * Storage de Imágenes en Firebase
     * Real Time Database 







