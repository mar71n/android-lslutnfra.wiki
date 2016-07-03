# Lección 5

Utilizamos RecylerView

La idea es que crea las View que ocupan una pantalla y a medida que tiene que scrollear las bindea con los datos que hay que mostrar.

Creamos un Adapter que hereda de RecyclerView.Adapter
y sobre escribimos estos tres métodos:
**onCreateViewHolder**, **onBindViewHolder**, **getItemCount**

Le agregue al Adapter tres contadores _static_ para ver como se comporta el "_reciclado_"

```
paso x onCreateViewHolder: 10
paso x onBindViewHolder: 92
paso x getItemCount: 112
```

Despues de scrolear unos 10 segundos,comprobamos que efectivamente llama a **onCreateViewHolder** como para una pantalla y uno o dos mas, y a los demás cada vez que escrolea tantas veces como requiera el usuario.

Lo muestro en el onStop() de la Activity principal ([Implementing the lifecycle callbacks](http://developer.android.com/guide/components/activities.html#ImplementingLifecycleCallbacks))


Cuando implemento el que muestre los registros agregados, parece que llama a **onCreateViewHolder** en cada _**adapter.notifyDataSetChanged();**_
```
paso x onCreateViewHolder: 45
paso x onBindViewHolder: 158
paso x getItemCount: 432
```

***

[Crear Un RecyclerView Junto A CardViews En Android](http://www.hermosaprogramacion.com/2015/02/android-recyclerview-cardview/)

[Tutorial De Listas Y Adaptadores En Android](http://www.hermosaprogramacion.com/2014/10/android-listas-adaptadores/)

[Patron master-detail y adapter](http://www.hermosaprogramacion.com/2016/01/patron-master-detail-android/)

***

### Pasos:

1. Incluyendo las dependencias

1. Definición de la **entidad** a representar

1. Definición del layout del item

1. Definición del adapter

     Definimos nuestro  propio **Adapter** heredando de **RecyclerView.Adapter**

     que de una **lista de entidades** completa un **ViewHolder** para el **Adapter**.

     MyViewHolder hereda de **RecyclerView.ViewHolder**

1. Colocar el el **RecyclerView** en el **layout del Activity**
