Una de las primeras funcionalidades en platzigram que vamos a agregar es la opcion de "Tomar fotos", para ello vamos a hacer uso del hardware de la camara, pero antes de eso tenemos que crear un nuevo fragmento que va a ser el encargado de tener toda la logica:

1. Lo primero que tenemos que hacer para agregar la funcionalidad de "Tomar fotos" en Platzigram es crear un nuevo fragmento en blanco. Para ello vamos a ir a nuestra carpeta de vistas (view>fragment) y damos click derecho sobre la carpeta de fragment para crear un nuevo fragmento:

    ![New Post Fragment](https://lh3.googleusercontent.com/xckZJiw_UdVzq_4uMFKjAawNcNnN47dzFMlHpd39QS--xjttIJSKBxjYYUbVtU6oKvEDUTYTex8FaJfLKAmEx1YOHYE4cMzfK_-scQaDHbbmZrWcoKI6xxZG2SGm2h5okAn18ZIShKVfAwbi7BOad9n4aaX586Dk8FSkv-LedE-cmB2jVJOjsPNUW1a4pYWq-uZi4BE_AuaC4jMt-Nz92dpIJioOYdZvlBdpdQiu0lmLqdgk8iZg32PBplR8IAITriBDggPaN0tJ4Mxku3vDV2CONv39Y5Aos3_LXgkAkIZ7-BQS8e_-8fOG409F6C4eBccA951N6YFB-MkPZtVbQAg7PWNZPe-IGvJ9Qq7guwC8e356gOuTuGscU4Eh6bBXx7XxF2GndgUsaAfjS_qd1AlXNu-Q-SrOj_UHwBpSOb79m1VvdEjVS0IC6CoYbPbnMc0T4c4zij1FHXVCxf-WyZVuLGsGXqj2s1IxRXeA8BeJDD5CMUKAksmvtCa-7H5vYWXHqwgQD_kjVAPpOWKPIhLb7lYyVn8xTZW7XY6GC5UNjplG3OgaBM8wuIIFW7rwOoyqeZIEv50mqZPHTXmrb2keAjJhaEPRRiSXs2isVnvfbAT-Hw=w1881-h847-no)

2. Ingresamos el nombre del nuevo fragmento, le vamos a llamar *"NewPostFragment"*, sin incluir los "factory methods" ni los "interface callbacks"

    ![New fragment](https://lh3.googleusercontent.com/s4OJtyjangc_ytZHflONCTQaQhhfl_M3VEoxSuIddAGD_so5XFvc_wIWwx294yk7W4Hc-1k0Hxk2R8EhRNUZkIcruo1R8C9UzzzMgp5AgaNwU-FtymewZjssvH3UAeFoT3mi8IOMLbyZc2p0EusrpNgnIaLSf_NC9iWXd3efYaqjN9AwpsKvJ7gHRoOqFU_25QAi2pHmlfOoF1RObHLw95DHYK4nYW1cP2vksHA59h4PmwbVYmTjJ048hcQlkxy2OLRisyfV4_FlchsLj88lH6e3ORkTrH50eO9rAF7g2OfGME8E4I9EAyu0XxYBvl1n6AeVret2Ce6X_nUH7ArjoheKV4sB1QU6Va0IQ7QI_9xeLW4DjoqL-948oVPya9EbDGn-m9WECTtvh8pbd9HQJ94A_6xynjC8_GE6EVtVKahsi2jXLJtPdNUhjc9hY66iTL0bWlNsb7wDTKUvva3bLoiNwYPrIaotX-xYOgUeT12x0tTCnffwYjmJRrhzrOdG0jBhIXZD42mfpb9QURlYiftldnH57ERD1I_8vWRh6gX1sL0v01x-mO3q3V7wCT_SfRzacKYgC6i9Zj5EoL9_vLDs8QqkvPAo6oYikCSbLIl5mZKvwA=w1226-h918-no)

Listo! Ahora que ya tenemos nuestro nuevo fragmento el siguiente paso es actualizar el layout para que contenga los elementos que necesitamos.

## Actualizando layout (fragment_new_post.xml)