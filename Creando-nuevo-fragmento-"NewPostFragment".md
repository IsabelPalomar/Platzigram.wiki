Una de las primeras funcionalidades en platzigram que vamos a agregar es la opcion de "Tomar fotos", para ello vamos a hacer uso del hardware de la camara, pero antes de eso tenemos que crear un nuevo fragmento que va a ser el encargado de tener toda la logica:

1. Lo primero que tenemos que hacer para agregar la funcionalidad de "Tomar fotos" en Platzigram es crear un nuevo fragmento en blanco. Para ello vamos a ir a nuestra carpeta de vistas (view>fragment) y damos click derecho sobre la carpeta de fragment para crear un nuevo fragmento:

    ![New Post Fragment](https://lh3.googleusercontent.com/xckZJiw_UdVzq_4uMFKjAawNcNnN47dzFMlHpd39QS--xjttIJSKBxjYYUbVtU6oKvEDUTYTex8FaJfLKAmEx1YOHYE4cMzfK_-scQaDHbbmZrWcoKI6xxZG2SGm2h5okAn18ZIShKVfAwbi7BOad9n4aaX586Dk8FSkv-LedE-cmB2jVJOjsPNUW1a4pYWq-uZi4BE_AuaC4jMt-Nz92dpIJioOYdZvlBdpdQiu0lmLqdgk8iZg32PBplR8IAITriBDggPaN0tJ4Mxku3vDV2CONv39Y5Aos3_LXgkAkIZ7-BQS8e_-8fOG409F6C4eBccA951N6YFB-MkPZtVbQAg7PWNZPe-IGvJ9Qq7guwC8e356gOuTuGscU4Eh6bBXx7XxF2GndgUsaAfjS_qd1AlXNu-Q-SrOj_UHwBpSOb79m1VvdEjVS0IC6CoYbPbnMc0T4c4zij1FHXVCxf-WyZVuLGsGXqj2s1IxRXeA8BeJDD5CMUKAksmvtCa-7H5vYWXHqwgQD_kjVAPpOWKPIhLb7lYyVn8xTZW7XY6GC5UNjplG3OgaBM8wuIIFW7rwOoyqeZIEv50mqZPHTXmrb2keAjJhaEPRRiSXs2isVnvfbAT-Hw=w1881-h847-no)

2. Ingresamos el nombre del nuevo fragmento, le vamos a llamar *"NewPostFragment"*, sin incluir los "factory methods" ni los "interface callbacks"

    ![New fragment](https://lh3.googleusercontent.com/s4OJtyjangc_ytZHflONCTQaQhhfl_M3VEoxSuIddAGD_so5XFvc_wIWwx294yk7W4Hc-1k0Hxk2R8EhRNUZkIcruo1R8C9UzzzMgp5AgaNwU-FtymewZjssvH3UAeFoT3mi8IOMLbyZc2p0EusrpNgnIaLSf_NC9iWXd3efYaqjN9AwpsKvJ7gHRoOqFU_25QAi2pHmlfOoF1RObHLw95DHYK4nYW1cP2vksHA59h4PmwbVYmTjJ048hcQlkxy2OLRisyfV4_FlchsLj88lH6e3ORkTrH50eO9rAF7g2OfGME8E4I9EAyu0XxYBvl1n6AeVret2Ce6X_nUH7ArjoheKV4sB1QU6Va0IQ7QI_9xeLW4DjoqL-948oVPya9EbDGn-m9WECTtvh8pbd9HQJ94A_6xynjC8_GE6EVtVKahsi2jXLJtPdNUhjc9hY66iTL0bWlNsb7wDTKUvva3bLoiNwYPrIaotX-xYOgUeT12x0tTCnffwYjmJRrhzrOdG0jBhIXZD42mfpb9QURlYiftldnH57ERD1I_8vWRh6gX1sL0v01x-mO3q3V7wCT_SfRzacKYgC6i9Zj5EoL9_vLDs8QqkvPAo6oYikCSbLIl5mZKvwA=w1226-h918-no)

Listo! Ahora que ya tenemos nuestro nuevo fragmento el siguiente paso es actualizar el layout para que contenga los elementos que necesitamos.

## Actualizando layout (fragment_new_post.xml)

Para el layout de "New Post" vamos a necesitar crear 2 elementos dentro de un CoordinatorLayout:

1. Un [include](https://developer.android.com/training/improving-layouts/reusing-layouts.html) que contenga la llamada al toolbar
2. Un [LinearLayout](https://developer.android.com/reference/android/widget/LinearLayout.html) que contenga 2 vistas
 * [ImageView](https://developer.android.com/reference/android/widget/ImageView.html) en donde sera mostrada la foto que vamos a tomar.
 * [Button](https://developer.android.com/reference/android/widget/Button.html) al cual le vamos a agregar un evento para tomar la foto.

Ademas de eso, vamos a crear un string que contenga el texto que vamos a poner en el boton, recuerda que lo tienes que crear tanto en values-en/strings.xml como en values/strings.xml para que tu aplicacion tenga el texto para ambos idiomas. Puedes asignarle el nombre que tu quieras, pero recuerda que debe ser lo mas descriptivo posible.

	<android.support.design.widget.CoordinatorLayout xmlns:android="http://schemas.android.com/apk/res/android"
		xmlns:tools="http://schemas.android.com/tools"
		android:layout_width="match_parent"
		android:layout_height="match_parent"
		android:fitsSystemWindows="true"
		tools:context="com.platzi.platzigram.view.fragment.NewPostFragment">

		<include layout="@layout/actionbar_toolbar"/>

		<LinearLayout
			android:layout_width="match_parent"
			android:layout_height="match_parent"
			android:orientation="vertical">

			<ImageView
				android:id="@+id/ivPicture"
				android:layout_width="match_parent"
				android:layout_height="0dp"
				android:layout_weight="9"
				android:scaleType="centerCrop"
				android:background="@color/backgroundtext_card"/>

			<Button
				android:id="@+id/btnTakePicture"
				android:layout_width="match_parent"
				android:layout_height="0dp"
				android:text="@string/new_post_take_picture"
				android:layout_weight="1"/>

		</LinearLayout>

	</android.support.design.widget.CoordinatorLayout>

Puedes revisar el commit [ca913d0](https://github.com/IsabelPalomar/Platzigram/commit/ca913d0778007c349497a390719843cae192b447) si tienes alguna duda de cualquiera de los elementos a crear en este paso.

El layout final deberia de verse de esta forma:

![new post layout](https://lh3.googleusercontent.com/IgDYqyZ9sj_QzHqT_DAAZWcwwFvYM6jj35QosUmg24cpy3RMQvdgV27sev78qhcduFZsmhngLV_niQ8OGBAzR_SSpO74P8AeUjdSgnvb7Kj-IeCanrHRNf97vjzLP9as2_cuDwT-WWY2zYqKX4TJ36ws1aM3_31XhQr-gcs9je72K5nztdRvWkJgHd_1HpLODbAI07Qmus05GVEcQxNhaE5KSI35Fn2Wg1yzrTTU8MN7wYkGokZp7p6-xO6sX9wLrzdQzxkcdhVAuKTCIgch4qigvUP10OM0ZilzJntC8r6xImVSyv8ImbiY_VEkNcsVqyvsRGsZdKEaxqTNX9nrGRLFRQYvV_aeayE0ahFjg7MFljdAXitz8obAvAjYhMUBHeqfmebp2wNWFz7B1BuKh2khiHoWUBfJMR07ClTeILUfET3XfCRxNxdJXvGxRg_kH7HUHLqaKFf0rhJVss4LOvs8aP_hmi-N1sZSf4lsayiWGu8PFVWcJx1DDFw6mgBm1KnrdAymlFaoqNGKC6ddHUrHxR-aJ2SEwyFTWFdsCC4CAZojpMmMi2Y5u-HIQ31jiv-NQEqdPz30YZ_1XLmPFqXpZcG-UEQKwJNQUQJx2Rrbyc1Uag=w641-h812-no)

## Mostrando nuestro nuevo fragmento

Ahora que ya tenemos definido nuestro layout el ultimo paso es mostrarlo:

1. Vamos a ir a el layout llamado **fragment_home.xml**, en ese layout tenemos un [FloatingActionButton](https://developer.android.com/reference/android/support/design/widget/FloatingActionButton.html), lo primero que necesitamos hacer es obtener el id de este elemento.

2. Una vez que ya tenemos el nombre del [FloatingActionButton](https://developer.android.com/reference/android/support/design/widget/FloatingActionButton.html) vamos a ir a nuestro fragmento llamado HomeFragment y vamos a obtener la referencia a este en el método *onCreateView*

        FloatingActionButton fab = (FloatingActionButton) view.findViewById(R.id.fab);

3. El siguiente paso es agregar un evento de tipo [OnClickListener](https://developer.android.com/reference/android/view/View.OnClickListener.html) que se va a ejecutar cuando le demos click al [FloatingActionButton](https://developer.android.com/reference/android/support/design/widget/FloatingActionButton.html)

        fab.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                //Add logic here
            }
        });

4. Por último, para mostrar el fragmento creamos una variable que haga referencia a **NewPostFragment** y remplazamos el valor de **HomeFragment** por el de **NewPostFragment**

        fab.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                NewPostFragment newPostFragment = new NewPostFragment();
                getActivity().getSupportFragmentManager().beginTransaction().replace(R.id.container, newPostFragment)
                        .setTransition(FragmentTransaction.TRANSIT_FRAGMENT_FADE)
                        .addToBackStack(null).commit();
            }
        });

El resultado es el siguiente:

![New post Platzigram](https://media.giphy.com/media/3o6ZsZ1UdP6mP08SOI/giphy.gif)


