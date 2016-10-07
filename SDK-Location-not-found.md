Error:
![SDK Location not found](https://lh3.googleusercontent.com/6Fc0D0Yo0jQOIgKoNDue7zzWjT6Y8Sz_CgF7ctFEdAH1XOihtnZX9UBpycmND3iQwkgIehnybAbW9CETAbH8A6nFojtMLO09Pih1ixWIbgUVEONnYrjxGvcGCJG9I6U7sf8jUvOiRMO_xrgLj68VAGsZcqxv5D9g7OIHaAqMuFERd0hhUnUbukP60KXHp-6-nF3-JCHN2GDKtSVZlkKe8430fRWTPuTAyu20RBGoj0Ien7o5ZnxIlAwG-N6AtHN-6marwVFlq8oclzpA_ZMJ8f8JVakg7j9YuCBwoGHZRQaNjFmlHmVzOAGWghGwzULkae5kMoijEuWva9_YKIMZZI0iac98y_BZIJlefASWziGYECgIk9CfINOweTjpe1-XV0xjoAMNvIVDw3O7zixUyGo5JUZJZZ8lHa_NgcJzLISNCKT462vZugO-hua6ij0ItIJCGwbzTcMGp6xjMxDJQsN2YpVr0lHWMQF_cTxqtWRsygoSWH0Uv8kMbeTtKKz8OaM07OrF_7xRiCcW76vbwhDs287b_oMfSQudBTKFURZOYwzSOzP625P_Lz78mm64x8rg2ZTsRt_a1PPA-aoBT2jaoGDNrUOFB0pbCHzbf3RwY3-D6g=w1127-h232-no)

Este es uno de los errores que pueden surgir al tratar de hacer checkout de nuestro repositorio desde Android Studio en Windows y sucede solamente si no tenemos nuestro archivo *local.properties* en nuestro repositorio. Este error pasa debido a que android no encuentra la variable de sistema llamada *ANDROID_HOME*.

Para resolver este problema realiza lo siguiente:

1. Lo primero que tienes que hacer es ir a tu Configuracion de sistema:
    
          Panel de control > Configuraciones > Sistema

2. Abrir la opcion de Configuraciones avanzadas

    ![System configuration](https://lh3.googleusercontent.com/_dOlb9MDRgRGKvHCe0f66dwLRpdx2LOaDrcKPF7pbuVXbr7DYHuSAOY_eiif3kW-U2aQh1q3O5uUw3qbEzqx4ygFg5VtGtJj9HYbkqm-zToPeT6mcL2Deya-s1gcWXosTiJyw7XfVESl6YHroY_fKAqZestSliHH55RzEaFJXejGz3rXTzHr4KIiGXTMSHLD2UGIG2pE3ebYZXqHNfdpcSIulpXL6Nfz3Umthq-KjoXsHhyVhgZwu6K5BYRKNeSkrVZOUyv82rOKq-pTnOPcWsTN-b0Hh_dT7cPek0TMZ61bi7-3DCy2H5kmnFAaCNw3KuXZotnZgmkeI_DjEoZ-KcmIssH9R30NrH3ywQYykzkao5V7tu17P7tdmil5IwawkjhrmDv5fl8iaViMXnIOaSAB29PFM1ZlczQvnjBpG8Xpzzhl_PqGf0aMDZcgLKiGpNdAbS345j136D6krOYzm-6kzbgSJHNdIIi7JDqQ7XG2IrjwCR2KXQpFRML7GnqIVDvEchnLsZ4ARq0sjHb783zFNFIAenVRVsWu9jSuSwGdjlq5x34u5oevn1-vUHym_xwMV3bfEdAO00-qVJAcmVK-g7tG9T4CJ2IEf-rnmE9aTaWBxg=w1195-h728-no)
     
3. Selecciona la opcion de *Variables de entorno*

4. Obten la ruta en donde se encuentra tu SDK de android, en Windows, normalmente se encuentra en:
        
          C:\Users\Your.name\AppData\Local\Android\sdk

5. Agrega la variable *ANDROID_HOME* a tus variables de sistema, el valor de esta variable sera la ruta en la que se encuentra tu SDK:

    ![System Variables](https://lh3.googleusercontent.com/BY8ALdbKw8UgZZVQppHLyV3ld1bFHnbGIfAZnMQdJ02C2Ahds_B4gHP-IM1E9Ce5Si_L2bu-LG7p5I3Mpq2FBJLvJV_NSG-J8rmxAuQO7CGmzapaz6wlElLvGeJUVhC5gPltj8fDCCE1s84v7OJYpKhY5skuySwcbFLX8LoocGYAjYfZHsZ07c9iLV7L-mN5Vr--c5WaY0tvX49euNTLS4uwBMm1oI26ZDKiOKKtnUTnbOdfv8a4uPJdixdR0Pk4tCXy3uo3utpc3xfPXQv_dWfzMA7VZXu2AUEcuCIWrA7YH-zexB-XDUlzpxdaP2IWx9Ckt-gCZzEWmBXeqkmFHLvJWiB7y_0wKD1fkpQbDdFsuQPdal9wk-wiISMNoVEEgs5q_pkZnkbI-9TaQvKfJORZ1u0KNWxuvKICTZS3XwV0JLIrQDo8rkzwhNhXVTem4NZ_7u4I8YAhnBMg_PkoEsM1ByWNlKV_mHlqfFAsuPJqFGCkahhFtcOwRbOoXDk_vVL-5LwuaHDdrphJQ5_mxo74NgEdOFza_DIg0dlAAaz_RfbWJM4_YV-8ZK0SD_al-EcU-DlbU-H35vvtpPHIMoIDaZBQe2ItPT0kkCMWqdi1dyX0qA=w635-h727-no)

6. Listo! Ahora ya puedes intentar hacer checkout de nuevo de tu repositorio desde Android Studio. En ocasiones tienes que reiniciar tu computadora para que Windows tome en cuenta tu nueva configuracion, despues de reiniciar, Android Studio no deberia de mostrarte ningun error.
