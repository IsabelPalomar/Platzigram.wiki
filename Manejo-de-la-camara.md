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

## Tomando una foto

En nuestro layout (fragment_new_post.xml), tenemos 2 vistas que vamos a estar utilizando: un *ImageView* y un *Button*, lo primero que vamos a hacer es agregar el [OnClickListener](https://developer.android.com/reference/android/view/View.OnClickListener.html) al botón para posteriormente crear un [Intent](https://developer.android.com/reference/android/content/Intent.html) para hacer uso de la cámara.

1. Por default el fragmento solo infla el contenedor principal con el layout de nuestro fragmento, como además de eso vamos a realizar otras acciones dentro de nuestro fragmento vamos a crear una variable de tipo [View](https://developer.android.com/reference/android/view/View.html) y regresarla al final de nuestro método **onCreateView**:

        @Override
        public View onCreateView(LayoutInflater inflater, ViewGroup container,
                             Bundle savedInstanceState) {
            // Inflate the layout for this fragment
            View view =  inflater.inflate(R.layout.fragment_new_post, container, false);
            return view;
        }

2. Obtén la referencia del botón y agrégale el [OnClickListener](https://developer.android.com/reference/android/view/View.OnClickListener.html), dentro del listener y crea un nuevo método llamado <code>takePicture()</code> el cual tendrá la lógica para hacer uso de la cámara.

        static final int REQUEST_IMAGE_CAPTURE = 1;

        @Override
        public View onCreateView(LayoutInflater inflater, ViewGroup container,
                                 Bundle savedInstanceState) {
            // Inflate the layout for this fragment
            View view =  inflater.inflate(R.layout.fragment_new_post, container, false);
    
            Button btnTakePicture =  (Button) view.findViewById(R.id.btnTakePicture);
    
            btnTakePicture.setOnClickListener(new View.OnClickListener() {
                @Override
                public void onClick(View v) {
                    takePicture();
                }
            });
    
            return view;
        }
    
        private void takePicture() {
        }

3. Creamos una variable que vamos a enviar en nuestro Intent, creamos el Intent de tipo [“MediaStore.ACTION_IMAGE_CAPTURE”](https://developer.android.com/reference/android/provider/MediaStore.html#ACTION_IMAGE_CAPTURE) e iniciamos  [startActivityForResult] (https://developer.android.com/reference/android/app/Activity.html#startActivityForResult(android.content.Intent, int))

        private void takePicture() {
            Intent takePictureIntent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
            if(takePictureIntent.resolveActivity(getActivity().getPackageManager()) != null){
                startActivityForResult(takePictureIntent, REQUEST_IMAGE_CAPTURE);
            }
        }

[startActivityForResult] (https://developer.android.com/reference/android/app/Activity.html#startActivityForResult(android.content.Intent, int)) es método que nos inicia una actividad que siempre nos va a regresar un resultado en el método **onActivityResult**, en nuestro caso, si el resultado es exitoso nos va a regresar nuestra imagen que tomamos con la cámara. 

Si probamos la aplicación en este punto al dar click en el botón, este va a abrir la aplicación de cámara de nuestro dispositivo en nuestro siguiente paso vamos a agregar nuestro [Bitmap](https://developer.android.com/reference/android/graphics/Bitmap.html) resultante a nuestro *ImageView*:

## Obtener el thumbnail 

Para poder obtener el thumbnail de la foto que tomamos y mostrarlo en nuestro ImageView, lo que tenemos que hacer es sobrescribir el método *onActivityResult* de la siguiente forma:

        @Override
        public void onActivityResult(int requestCode, int resultCode, Intent data) {
            if (requestCode == REQUEST_IMAGE_CAPTURE && resultCode == RESULT_OK) {
                Bundle extras = data.getExtras();
                Bitmap imageBitmap = (Bitmap) extras.get("data");
                ivPicture.setImageBitmap(imageBitmap);
            }
        }

Dentro de *onActivityResult* estamos obteniendo el resultado que nos regresa la aplicación de cámara en los extras <code>Bundle extras = data.getExtras();</code> y agregando el Bitmap resultante a nuestro ImageView, recuerda que tienes que agregar la referencia al ImageView en onCreateView de la siguiente forma:

    public class NewPostFragment extends Fragment {

        ImageView ivPicture;
    
        @Override
        public View onCreateView(LayoutInflater inflater, ViewGroup container,
                                 Bundle savedInstanceState) {
            //other code ..... 
            ivPicture = (ImageView) view.findViewById(R.id.ivPicture);

        }
    }

Ahora si pruebas de nuevo Platzigram, ésta además de abrir la aplicación de cámara te muestra el resultado en el *ImageView* sin embargo, la imagen solo es un thumbnail, que podríamos utilizar para un ícono o un ImageView pequeño, pero en nuestro caso necesitamos el archivo en tamaño original, para ello necesitamos guardar nuestra imagen en el dispositivo, en el siguiente paso vamos a ver como hacer esto.

## Obtener la imagen en tamaño original

Para poder almacenar la imagen en tamaño original lo que tenemos que hacer es crear un archivo en donde la imagen será almacenada en el dispositivo. Este proceso es un poco más complejo, pero nos permitirá mostrarle una imagen de mejor calidad al usuario y posteriormente poder almacenarla en alguna base de datos, por ejemplo. Los pasos para realizar esto son los siguientes:

1. Agrega el permiso de escritura de archivos en el archivo **AndroidManifest.xml**, en caso de que no lo hayas agregado antes:

           <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />

2. Crea un método que se encargue de crear un archivo temporal en el cual será almacenada la imagen que nos regresa el Intent: 

        String mCurrentPhotoPath;
    
        private File createImageFile() throws IOException {
    
            // Crea una nombre para el archivo de imagen en base a la fecha actual
            String timeStamp = new SimpleDateFormat("yyyyMMdd_HHmmss").format(new Date());
            String imageFileName = "JPEG_" + timeStamp + "_";
            File storageDir = getActivity().getExternalFilesDir(Environment.DIRECTORY_PICTURES);
            File image = File.createTempFile(
                    imageFileName,  /* prefix */
                    ".jpg",         /* suffix */
                    storageDir      /* directorio en el que será almacenado*/
            );
    
            //Guarda un archivo: Vamos a utilizar este path cuando necesitemos guardar nuestro archivo
            mCurrentPhotoPath = "file:" + image.getAbsolutePath();
            return image;
        }

3. En este paso vamos a actualizar nuestro método *takePicture()*, ya que ahora tenemos que mandar llamar a nuestro método *createImageFile* para crear el archivo y agregarlo a un extra antes de abrir la cámara:

        private void takePicture() {
            Intent takePictureIntent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
            if(takePictureIntent.resolveActivity(getActivity().getPackageManager()) != null){
    
                // Crea el Archivo en donde se guardará la imagen
                File photoFile = null;
                try {
                    photoFile = createImageFile();
                } catch (IOException ex) {
                    Log.d(TAG, getString(R.string.new_post_error_create_file));
                }
                // Continua solamente si el archivo fue creado exitosamente
                if (photoFile != null) {
                    Uri photoURI = FileProvider.getUriForFile(getActivity(),
                            "com.platzi.platzigram",
                            photoFile);
                    takePictureIntent.putExtra(MediaStore.EXTRA_OUTPUT, photoURI);
                    startActivityForResult(takePictureIntent, REQUEST_IMAGE_CAPTURE);
                }
    
            }
        }

4. Debido a que estamos usando el método [getUriForFile](https://developer.android.com/reference/android/support/v4/content/FileProvider.html#getUriForFile(android.content.Context, java.lang.String, java.io.File)) de FileProvider, tenemos que configurar un FileProvider en nuestro manifest. Previamente podíamos poner el URI utilizando <code> file:// </code> pero con las versiones apartir de Android N esto nos regresaría una excepción de seguridad de tipo [FileUriExposedException](https://developer.android.com/reference/android/os/FileUriExposedException.html). FileProvider nos permite tener una forma genérica para almacenar archivos:

            <provider
                    android:name="android.support.v4.content.FileProvider"
                   android:authorities="com.platzi.platzigram"
                    android:exported="false"
                    android:grantUriPermissions="true">
                    <meta-data
                        android:name="android.support.FILE_PROVIDER_PATHS"
                        android:resource="@xml/file_paths"></meta-data>
            </provider>

    Además de la definición de nuestro provider en el manifest tenemos que crear un archivo llamado file_paths sobre resources > xml, este archivo solo tiene la definición de en donde seran almacenadas las imágenes de nuestra aplicación: 

        <?xml version="1.0" encoding="utf-8"?>
        <paths xmlns:android="http://schemas.android.com/apk/res/android">
           <external-path name="Platzi" path="Android/data/com.platzi.platzigram/files/Pictures" />
        </paths>

5. Agregar el archivo a la Galeria de Imágenes, para ello vamos a crear un método que se mande llamar el media scanner de Android, este se encargará de agregar nuestra nueva imagen a la Galeria. Una vez agregado, el archivo se encontrará en la galería de imágenes y podrá ser utilizado por otras aplicaciones:

        private void addPictureToGallery() {
            Intent mediaScanIntent = new Intent(Intent.ACTION_MEDIA_SCANNER_SCAN_FILE);
            File f = new File(mCurrentPhotoPath);
            Uri contentUri = Uri.fromFile(f);
            mediaScanIntent.setData(contentUri);
            getActivity().sendBroadcast(mediaScanIntent);
        }

6. El último paso es actualizar nuestro método *onActivityResult*, ahora que ya tenemos el path de nuestra nueva imagen no es necesario obtenerla desde el resultado, ahora vamos a utilizar Picasso para mostrarla solamente y además vamos a agregar un [Toast](https://developer.android.com/reference/android/widget/Toast.html) para mostrar el de la imagen al final del proceso:

        @Override
        public void onActivityResult(int requestCode, int resultCode, Intent data) {
            if (requestCode == REQUEST_IMAGE_CAPTURE && resultCode == RESULT_OK) {
                Picasso.with(getActivity()).load(mCurrentPhotoPath).into(ivPicture);
                addPictureToGallery();
                Toast.makeText(getActivity(), mCurrentPhotoPath, Toast.LENGTH_LONG).show();
            }
        }

El resultado de esta práctica es lo siguiente:

![Take Picture](https://media.giphy.com/media/26ufkaLIFlZQC3fhu/giphy.gif)

Ahora con Platzigram podemos tomar fotos y almacenarlas correctamente en el dispositivo, el siguiente paso es guardar la imagen no solamente localmente, si no en algún servidor para que otros usuarios de la aplicación también puedan verla, para ello vamos a aprender como utilizar [Firebase](https://firebase.google.com/) en el siguiente tema.





