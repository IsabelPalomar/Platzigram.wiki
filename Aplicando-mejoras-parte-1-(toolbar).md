Al finalizar cada tema vamos a aplicar mejoras que serán opcionales, pero que ayudarán a que nuestra aplicación se vea mejor. 

Nuestra primera mejora va a ser agregar el toolbar en el fragmento:

1. Crea un string con el título del fragmento:

   values/strings.xml
       
           <string name="new_post_title">Nuevo Post</string>

   values-en/strings.xml

           <string name="new_post_title">New Post</string>

2. Creamos un método en el cual vamos a definir el toolbar y su configuración inicial, este método ya existe en otros fragmentos creados la version 1 de Platzigram:  

        public void showToolbar(String title, boolean upButton, View view){
            Toolbar toolbar = (Toolbar) view.findViewById(R.id.toolbar);
            ((AppCompatActivity) getActivity()).setSupportActionBar(toolbar);
            ((AppCompatActivity) getActivity()).getSupportActionBar().setTitle(title);
            ((AppCompatActivity) getActivity()).getSupportActionBar().setDisplayHomeAsUpEnabled(upButton);
        }

3. Por último mandamos llamar el método de showToolbar en el *onCreateView* de nuestro "NewPostFragment":

        showToolbar(getResources().getString(R.string.new_post_title), false, view);

El resultado de estos cambios es que ahora nuestra aplicación muestra el fragmento "NewPostFragment" con el título que definimos:

![Mejoras parte 1](https://media.giphy.com/media/3o7TKWFtTxTLSEOju0/giphy.gif)







