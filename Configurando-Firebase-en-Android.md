Para iniciar a usar Firebase en nuestra aplicacion lo primero que tenemos que hacer es ir a [https://firebase.google.com/](https://firebase.google.com/) e iniciar sesion utlizando tu cuenta de Google.

## Creando un proyecto en Firebase

Una vez que hayas iniciado sesion los pasos para empezar a utilizar firebase en la aplicacion son los siguientes:

1. Ir a la consola de Firebase, esto dando click en la parte superior derecha de la pagina

    ![Firebase console](https://lh3.googleusercontent.com/d_jcH120Ld9HpSPu8EquaSYiZZukGD7h9sdkfFVut7YHoK9PD8iTyqilLKuLEPSHeIXIrper-3m5fnJl-czXDYeg7yiHx5_RVXk9_e7P-jxzUZWGm8uB-R-uWF0tS9eW12hirWgccV88g-WOU2LUgNR-gDowE1LPnoxdBwhdesnh26ClmRFrh4iri1vC3lPkjU2UPjiAZTGzSFLm-OHXA402mgYvUOO6KDUCXa2iYRlxFXnaZglQA3jZLx6-pNNyy0FiZ59Rx1rcUFv8NBkIvNIeTd6CJDZ7ctIqU5DHxV-OltfFiGzpVuRp2CHZCXdMd3heXxalxAEfT0wfj84XjPIR2bJEchM9QJMRCU6_thUgj_6Gw-CTZSDdJBavSEM7UZfGW034OwHx5Aml3TZev9fhYTYJpXwN9bzDvYuYBAINI9UFmfW1rAULLXvD-0Sirh6ktqS3US9JGmrejhcjB_-D4HTfVy5QBNRsexKF60uMtQt4f-U30Lc6LzgvweyhpjPODVoDkCvO2BwTYChWOkyWUahHG6qzkhgu2yyXhXy43Y3I1HgHYZxROqEf07LsoWFGMzEoSD4tina1U_jU82YJIfknoXqB-SYX7s9uHpOJJJVvYQ=w1885-h631-no)

2. Una vez que iniciaste sesion, el siguiente paso es crear un nuevo proyecto de Firebase en donde tienes que agregar el nombre de tu aplicacion y la region en donde va a ser utlizado:

    ![New Project](https://lh3.googleusercontent.com/kiZh3vtI2yIm6fA7DPQSyY5F1oFOOQMvD9Q_6zQTfCw8KOE5n1fTkNsgCMaAckluEFlNuUcaSGwzeUeeR7sIJ3zq42AWzedpA8lk8VUs-gHCcseGiAm3dnFa5YvtJI_UWhfmk5X0KSFs_kxBhxfYx6M6uMdnNQVNvIba699k9aUvHtbJMorJ5sZwAD3OkMMZasYJtru9i06BbO7G_EaIofi_HbYCxnk4518sd8sH_kLCUWzLpsi173NqXr3uLIt6T3I8NRriqYx5q0xxENFo4aQAsfmWVT7ZBHi9YEk-twN3rrnc9JPX0yiE06i3kBY7qxH8C-7CY54LEdj5XwrPnrFOJXkQNARplxyCSXvUzjJbm8pjqKBMcwFFT4iqNdnN9GLSXA-LV6AX6kizn7L0jhwMDJ4M_Kqb_RgkYbdAybBguY8ETSJ7jXuDLR1-zyYRdJhYfHGMhhfkM53JHrDougZ0BeFxV3GiCtRty-h_eJNSynV26KN3rKVAsJ-37VDB5qVLAqwOVHfFE_Sa0XHL_Yn3PVCii4EMPMPZ3lEEBHvVdIFQou4Dw_3yZg4Ka-OdLhzrjj_6aNtU1hv1b69rsYsazOEwfPeqTGtGP72cpATDGo8acg=w1541-h745-no)

Despues de crear un proyecto Firebase te va a mostrar en el dashboard 3 opciones para poder iniciar la configuracion, en nuestro caso vamos a seleccionar la opcion de android. 

![Configuracion Android](https://lh3.googleusercontent.com/sG8PkYhVUmdpuOnL8bEMjfFwEH_nl7dHLz0ODTgEhwN9tkt8oa_ZbnqtMO7V6u5MxYkpWrqDJP0dUFi8qoDu5bg5AiFOdpmxtGexLyq7MP3JDqA4l_h-rUSRdEOJWF43fUdBph_vkum-_T_TzL-OWTGxhii0XD3UnsLsAVWTfq2UTOVvyWVytohCy6FGF_h-c3CVRmnLKMMs2mp5VN3BqWkKSjTMWQYXUn66HsnfFsu3Zxxyni9xKP2mFRbhLoB23BlvA-QEZRECRYlPviESUSHFdix-S2rMWW6w9xqJkfozqZxF-p97hnmZQ4Dx1V436tL3YctZ636RJ4CxVG6qxu3zPrVvb2Lt0gk7snBFlXsx0ke1fzX_jkzUZWzz2sbfi33-ovSmR95LIVHh9U-rwFodvgXh9yh7xXVodYrJxQvAb-OFy5GuRPedUBpPewJmJLQF6x_5Y0NuINLU1XWQWSu_Ryoe64fTtgc8t0NYbkDJwL9HxsOEfOEnJDGyqp26UsDe76fL0JABS85x5rTkirkK6snApbSVBsMEKlI2MVa5uzg_GcAO5JIsCjeaLipg5FUuwW9WzxUw8KB7YJVG6_s73T04CGi2uTVkBKXwrc4qWGajUA=w1511-h602-no)

En el siguiente punto vamos a realizar la configuracion para obtener un archivo [.json](http://www.json.org/) que contendra las configuraciones necesarias para que nuestra aplicacion pueda utilizar Firebase.

## Agrega Firebase a tu aplicacion Android 

Tenemos que seguir 3 sencillos pasos para configurar correctamente Firebase en tu aplicacion Android:

1. Agrega los detalles de aplicacion especificando el nombre del package de tu aplicacion y el certificado SHA-1 si vas a agregar la funcionalidad de "Login con Google", en nuestro caso no lo agregaremos porque solo vamos a implementar Login con email y con facebook:

    ![Configuracion parte 1](https://lh3.googleusercontent.com/1WpFmC5PULUdVnGmWc_Oo5j9r3wsD1hXHNZ4vzROOblm_HyTeoumy-DxNQ1GuhnQ28esNRE5EmnXRPMg20Z7DnKvGZOQzhfrqHe6S5VUXogtDZ9tDqFj5AxKyPHCqSI79FruCUsToJKGyR7TJngebZ6ZX6jWrCd-hUOSv1SM0kTpLiwuuX3PP6CZ1j_G3l0mVfgqCLJkt7WqFhbI7Br4_lUqoYvPFElTUhS4PTaG63vN0wB9_n-FNdyM3AyrwW3Q7JLAzYXSLvlcR9fXVqWVa_6eoV50VVr7aKjWyBX8KoZEUJh2YZYotJeKVo9WPQlY90x8vbN13-0yQ97br_pCYqFRM8A4A61m9wNziGStzNF7Tzosht_YsAoHfvKyUG6XU16SublyRCeDPz6Y94jnxOUME5LIRVVkk_-U5YVczsRTQ43_f68V7ajoEd76V130ZaBUQrci_REE6LCKcsIdq9jUF0xdOT27PScIAAlU41v5lWREC_EH-F96GQNprfBsNWCeDTzjwKk6DDSMbZ7-76beHYijuB-PE96opcQs3lQ_dNkLVnxzD_hjulqm83fa5H_U8Eyv0smZvG9xauxhn6AdGOf7jZwjsdiZaFckDPhbUarsIQ=w1040-h790-no)

    Despues de agregar los detalles da click en "Add App" o "Agregar", Firebase creara un archivo llamado [google-services.json](https://developers.google.com/android/guides/overview)

2. Ahora que ya tenemos nuesto archivo de configuracion [google-services.json](https://developers.google.com/android/guides/overview) tenemos que agregarlo a nuestro proyecto de android, bajo la carpeta de **app**. Ve a Android Studio y cambia el tipo de Vista a "Project" o "Proyecto", abre la carpeta de "app" y mueve ahi tu archivo [google-services.json](https://developers.google.com/android/guides/overview).

    ![CONFIGURATION P2](https://lh3.googleusercontent.com/QsIBwgScd8wYAhiWAJyRPAxPHswZgP6iV0EqIVqjHDmvXSXVu-jwWpfKvaFgsNhNaXNLhxCEbeUUTXStrgXaOCKbs3BVgX9L98PKrYF23nWF3qDfvnSwPJtqEshFe6_azAUc2Tpi_bJasuXc6Q61z6QVVLrAzvYhlkysw7H78k9sRK0RRsXXfmXZp5LGqEj1WcBmcU11tslG4A-1EnGpy8D3krSKkCthlESugkQQYO1Wh9eS_XNJKmtZpH0ZMDDvfr2pK4utQrHVwhCHMl9xZiq8Aom1iUFowlw2HkmFTU4jAlegmfSxwLAhaG50j50dDNjfsI9HviEYJFdPQ_AFdSWJV5tjYUHaUAuutEHwg6Zio0Z4NllhZjyNA5C10gKab_LPcxVGBq0VVPydbvBIEv8_ZfXVt23ZhaH31NdgO_-LSCE7j0kRAu_a5IL0F61XSxUVom_Gr0pMTJiwyr97bGA7D3hrY68swkC4cshfMvWqfiSB-IGzyRyj2VYfq4FSIYP0A6e3qUEiTFZseNqsaMgyRVPERQJFviIKNwbgW3Umgpb4Xo0ZTUwn1OhrHfc1MCw-ntUX47Uyw45XX5FAYMd_kizyMP4jILe4oaooIJIXLMbByw=w1038-h884-no)

3. En este ultimo paso vamos a agregar las dependencias necesarias a nuestro proyecto:

    3.1 Agrega la dependencia a [Google Play Services](https://developers.google.com/android/guides/overview) a tu archivo build.gradle a nivel de Proyecto (< project >/build.gradle):

        buildscript {
          dependencies {
            // Agrega esta linea
            classpath 'com.google.gms:google-services:3.0.0'
          }
        }


    3.2 Agrega el plugin de [Google Play Services](https://developers.google.com/android/guides/overview)  al final de tu archivo build.gradle a nivel de aplicacion  (< project >/< app-module >/build.gradle):

        // Agrega esta linea el final del archivo
        apply plugin: 'com.google.gms.google-services'

    3.3 Finalmente, [sincroniza](https://developer.android.com/studio/build/index.html#sync-files) los archivos .gradle presionando la opcion de sincronizacion disponible en la parte superior derecha de Android Studio.
    
    ![configuration gradle](https://lh3.googleusercontent.com/sDXteVxgZRl6GlRWOZYtCoU7pnd658TwlxPiXWbkBD99ZB3TWdopHpaOFUfU1o3zhv1eHfaDeBMhww2ci6DFiL0GhMeyAExZnynWTmIRWdhyi-mSO-MA12_fGdPZCtZh0gbohQMzEedWwqx2fuvReioMKKEi5WRzK_b5zeoJV83pJiGj1XW3MuQhIXM-f6JpITGqOs24uF8vR5AXIjyos2OvtzqxASP5bf6LmtN5tQ95MIAlwEPjDBfkpDFheanSyqopqcoQVBgeRgVOfXAwxu-8Hu6QYRAUOWDrZFa6323ENTrNXgaiEQHpgsSe2swiW5sBkdkdpHsSfPDNXsfuXg9cX-mZMyTBYWwTnQ_6YE6_6QuFkDAIKWPIqfbe4lsaOQFaJDoFgTXnSxX2b01QITIaQGxUbvhfb0fTGwj4uBAl5VSelvuE1NQrWVGGIbCpDlBPYm8WEFB9ADbJbXUgMnfEiosp-5JyoV-oNBUrACbA1xHmXwDluw7Fn7ALm8WqX8sp4KwWuVdsQT9PruiwSjvpT8GyT5zdXYTIYI1R1VyZfGtrMHXVbrGcWAZ4i_iJbkV4Prj3biur0MaoAokNv57p_hL0XC2Up4IgY-QNL-H1l3tI6g=w797-h852-no)

Listo!!!
Ahora ya tenemos la configuracion basica para empezar a utilizar los servicios de Firebase en nuestra aplicacion. En platzigram lo siguiente que tenemos que hacer es Creacion de cuentas y login de usuarios utilizando email y contrasena utilizando [Firebase Auth](https://firebase.google.com/docs/auth/).





