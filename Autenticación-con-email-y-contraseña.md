En este modulo vamos a utilizar [Firebase Auth](https://firebase.google.com/docs/auth/) para agregar las funcionalidades de *Creación de cuenta* y *Login de usuarios* a Platzigram. 

Con [Firebase Auth](https://firebase.google.com/docs/auth/) puedes implementar un sistema de autenticación completo que admita correo electrónico y contraseña, Facebook, Twitter, GitHub, Google Sign-In o tu propio sistema de autenticación personalizado.

## Configurando [Firebase Authentication](https://firebase.google.com/docs/auth/) en Android

El primer paso para poder utilizar [Firebase Authentication](https://firebase.google.com/docs/auth/) es realizar la configuracion inicial agregando la dependencia a tu proyecto y habilitando esta caracteristica en la consola de Firebase:

1. [Agrega Firebase a tu proyecto Android](https://github.com/IsabelPalomar/Platzigram/wiki/Configurando-Firebase-en-Android)

2. Agrega la dependencia de [Firebase Authentication](https://firebase.google.com/docs/auth/) en el archivo **build.gradle** a nivel de aplicacion y sincroniza:

        compile 'com.google.firebase:firebase-auth:9.6.1'

3. Habilita la opcion de inicio de sesion con Email/password en Firebase:
    
    3.1 Ve a la consola de Firebase de tu proyecto selecciona selecciona la seccion de *Auth*

    3.2 En el tab de *Sign in* habilita la opcion de inicio de sesion con Email/password y guarda tus cambios.

![Enable Sign in](https://lh3.googleusercontent.com/eLjvtLNkUJ5YGCfVQyHfkqxudG212bKH391LiotXB0BVv7Yjesn-vz5l11JNNsou9bgQipfCmzEMm24_Dd8_UJb8wDgq-2BC99m_gQukMzskBiaYSvXKyWhbATx7ydERJhwx_IcznenpUh29DwINsfXhB2Njuwc8WP1fC3W8k66p-52NClok393p64xgLO9oSI7SoPSkfz3zszU2PR20rDlI1kESomYPSmttYzuzlw_XbKI749OxnQxqrYfllyBgN-HZiTueu50QXG7ZraHkQ7ztHMW3cKNYYKvpM1yoNPvhuAStrqi2b6Keer-mek41GUSnx43xRtOkkVVRXsLkrlE36dGEZgLLxqr2OVeloz_TyZAKHIK-xJeUp2YJlO1Si2i8IYukIOBhvMHDwrgTrhMVqJ1jtcngnUILWO4ok4mSxr5DW0rM_Ta9jXBdR1CJcRJffWhJFHDv-cooIH2Nhsx7VXWGyFkGArukmZR3iNoSavLUKwYgpn3EVpd-SX3MgAqTNUUqw946lEeAf9pJ2hXp783S7W5iiI88zqVKVJsidJc2ORkBervpXY6RRaKEm5sFAgQBj4BM4486z-rKMn8ctPZffKdqMN-gfrLRG2UxfRVWLg=w1371-h795-no)

## Creando una cuenta de usuario en Firebase Auth

Para guardar los post de cada usuario en Platzigram tenemos que implementar la creacion de cuentas de usuario primero. En la version 1 de Platzigram se creo el layout a utilizar en esta funcionalidad: **activity_create_account.xml**.

![Create Account layout](https://lh3.googleusercontent.com/xoqzEfCTrB-sz8cJcf8E5yHTZ_09vEz4in0dm3sI3aDYepNcD3ipSvHbXvhgNjJam1L6IcMIGRzikY7baSrYK3nu4KSPXKzKp1mTqZd9YqrOTcpPygKOXDoA2-fG0sAFVtgcAHsu1Mem1miQxnRC4USkkTtzumI8pzJZ6bZGFp1LHOCd5my-4detP6PbXJmI35ETJvy8lMAdHmj2OA3MRGaY98TEYbQ4aEC3QbcsVzpDk_g5RjJygb89EGLZBfWvcbAwH-CZwDVtrJPVXBKcsqmjTGH3Fj7QBAdET8ZpWJhwJEQNHlPMKVzvXFl8EN5JFRzxlxryuo7CMLi0IOr7P6hUYww7NgHa5jhHB1ESWSfio5sIbNAW4fEvBVVhM7rsfjb2lHVAlKbzaD7Bc4rQvBAOFU6OrWC8d2yo0yyS9FywNQHUL8Yx9gKEUX-LjkiXP28PAFIYW6AHLG3dXp9-jtQroL3BrFdN2YmhI1Pw3-ARHrLDzynwDz_sGnWWwslC7ppa9p3MrYrmrgAazVhVSzGljWgH6oI6UD2anBlVrSP910Fut71kG22b-9p4AQzIz25YGh34ff5acznddduwUXAx7qFLmv08Ls0mIDpiUwR6IDYcBg=w539-h852-no)

En este layout **activity_create_account.xml** tenemos 5 [TextInputLayout](https://developer.android.com/reference/android/support/design/widget/TextInputLayout.html). Vamos a guardar los valores de correo, nombre y password en Firebase auth e implementaremos la logica de *Creacion de Cuenta* en la clase de **CreateAccountActivity** siguiendo los siguientes pasos:

1. Crea una variable de tipo FirebaseAuth en la clase de **CreateAccountActivity** y obtén la instancia de FirebaseAuth en el método onCreate:

        private FirebaseAuth firebaseAuth;
        // ...
        firebaseAuth= FirebaseAuth.getInstance();


2.- Por ahora el boton de nuestro layout aun no realiza ninguna accion asi que lo siguiente es obtener el valor del boton y agregarle un [OnClickListener](https://developer.android.com/reference/android/view/View.OnClickListener.html):

        Button btnCreateAccount = (Button) findViewById(R.id.joinUs);
        btnCreateAccount.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
               //Logica para validar crear el usuario
            }
        });


3. Crea las validaciones necesarias para tu aplicacion, en Platzigram necesitamos asegurarnos de que el usuario no introduzca valores en blanco y que ademas la contraseña y su confirmacion sean iguales, de lo contrario le mostraremos al usuario los errores en nuestros [TextInputLayout](https://developer.android.com/reference/android/support/design/widget/TextInputLayout.html) correspondientes:



Cuando un usuario nuevo inicia sesión usando el formulario de inicio de sesión de tu app, completa los nuevos pasos de validación de cuenta que tu app requiere, como la verificación de que la contraseña de la cuenta nueva se escribió correctamente y cumple con tus requisitos de complejidad.


4. 

## Autenticación de usuarios utilizando email y contraseña



2. Crea un AuthStateListener de Firebase, este se encargara de responder a cualquier cambio de estado en el inicio de sesion del usuario (este listener lo vamos a nec)

Configura unAuthStateListener que responda a los cambios en el estado de inicio de sesión del usuario:

		private FirebaseAuth.AuthStateListener mAuthListener;

		// ...

		@Override
		protected void onCreate(Bundle savedInstanceState) {
			// ...
			mAuthListener = new FirebaseAuth.AuthStateListener() {
				@Override
				public void onAuthStateChanged(@NonNull FirebaseAuth firebaseAuth) {
					FirebaseUser user = firebaseAuth.getCurrentUser();
					if (user != null) {
						// User is signed in
						Log.d(TAG, "onAuthStateChanged:signed_in:" + user.getUid());
					} else {
						// User is signed out
						Log.d(TAG, "onAuthStateChanged:signed_out");
					}
					// ...
				}
			};
			// ...
		}

		@Override
		public void onStart() {
			super.onStart();
			mAuth.addAuthStateListener(mAuthListener);
		}

		@Override
		public void onStop() {
			super.onStop();
			if (mAuthListener != null) {
				mAuth.removeAuthStateListener(mAuthListener);
			}
		}
