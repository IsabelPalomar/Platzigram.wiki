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




