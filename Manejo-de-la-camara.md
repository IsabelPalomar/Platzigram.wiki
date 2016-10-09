Para hacer el uso del hardware de la cámara en Android tenemos 2 opciones: 

|[android.hardware.camera2](https://developer.android.com/reference/android/hardware/camera2/package-summary.html)|[Intent](https://developer.android.com/reference/android/content/Intent.html)| 
| ------------- |:-------------:| 
| API de android para el control de cámaras. Permite personalización del uso de la cámara.| Nos permite una acción del tipo [“MediaStore.ACTION_IMAGE_CAPTURE”](https://developer.android.com/reference/android/provider/MediaStore.html#ACTION_IMAGE_CAPTURE) para poder hacer uso de las funcionalidades básicas de la cámara.| 

En Platzigram vamos a hacer uso de la cámara utilizando un Intent ya que no vamos a hacer personalización de las características normales del hardware de la cámara.

## Agregando las configuraciones y permisos necesarios

1. Lo primero que debemos definir en nuestro archivo **AndroidManifest.xml** es que vamos a hacer uso del feature de la cámara de la siguiente forma:

           <uses-feature android:name="android.hardware.camera2" android:required="false" />

En este caso, estamos definiendo en <code>android:required="false"</code> que el uso de la cámara no es indispensable en Platzigram, en caso de que en nuestra aplicación sea bastante importante el uso de la cámara se tienes que especificar que la cámara si es requerida <code>android:required="true"</code> y notificarle al usuario que necesita un dispositivo con cámara para poder obtener una mejor experiencia al utilizar la aplicación.

2. Además de tomar la foto utilizando la cámara vamos a necesitar almacenarla en algún lugar, para ello, necesitamos agregar en el archivo **AndroidManifest.xml** el siguiente permiso:

           <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />

## Obtener el thumbnail 

## Obtener la imagen en tamaño original



