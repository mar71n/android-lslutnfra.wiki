# Lección 3

1. Componentes de una aplicacion

     i. [App components - Android Developers](http://developer.android.com/guide/components/index.html)

1. Patron MVC

    Se puede pensar que los **Layout son la Vista**, que muestra según las indicaciones y datos que le provee el Activity y comunica al Activity las interacciones con el usuario,  
    que el **Activity es el controlador** que maneja la vista, respondiendo al usuario y al modelo, enviando a la vista datos que toma del modelo, y al modelo datos que vienen del usuario vía la vista.
    y el **modelo** serian las **clases propias del proyecto**

    Para estar implementando el patron, hay que asegurarse que las capas interactúan según esa lógica

   ```
        Modelo                Vista
              \             /       
                Controlador         
   ```


1. Ciclo de vida de una app

    ![ciclo de vida de una Activity](http://www.hermosaprogramacion.com/wp-content/uploads/2014/08/android-ciclo-vida-actividad.png)

1. Internacionalización y Localización

    i. Resources: Strings, Colors y Pictures

    [Archivo Strings.Xml](http://www.hermosaprogramacion.com/2014/08/android-studio-proyecto-en/#strings)

1. Ejercicio: implementar una calculadora

   Segun el idioma de ingreso configurado en el teléfono, el float usa "." o "," como delimitador:

   ``` java
   Float fa = Float.parseFloat(sA.replace(',', '.'));
   ```

   Podria formatear así:

   ``` java
   return String.format(Locale.US,"%04.2f",fr);
   ```
 
   para asegurarme de que no cambia . por ,