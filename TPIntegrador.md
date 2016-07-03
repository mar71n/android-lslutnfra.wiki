# TP Integrador

## Un **ViewPager** con tres **TAB**s: Información, Niveles, Ayuda

1. Agrego el **ViewPager** en content_main.xml
1. los layout de los **Fragment**: layout_informacion.xml, layout_niveles.xml y layout_ayuda.xml
1. las clases de los **Fragment**: InfoFragment.java, NivelesFragment.java y AyudaFragment.java
1. un adapter **FragmentStatePagerAdapter** : MyScreenSlidePagerAdapter.java
1. seteo el adapter al **ViewPager** en MainActivity.java
1. agrego el **TabLayout** en activity_main.xml
1. implemento getPageTitle(int position){...} en el adapter : MyScreenSlidePagerAdapter.java
1. seteo el **TabLayout** en el **ViewPager** en MainActivity.java

![](https://3.bp.blogspot.com/-6ffysHOlB70/V1X5rfk_ylI/AAAAAAAAAsg/B0su5DrpmQcWUfABu_gBTcek_gr5eOQSgCLcB/s1600/ViewPager.png)

***

## Un **Navigation Drawer** que apunta a los tres **TAB**s y a dos activitys independientes

1. encierro el activity_main en un **DrawerLayout**
1. en activity_main.xml, debajo del **CoordinatorLayout** existente agrego la **NavigationView**
1. agrego el menu _menu/activity_main_drawer.xml_ y su header _layout/nav_header_main.xml_
1. en _MainActivity_ implemento la interfase **OnNavigationItemSelectedListener**, en _onNavigationItemSelected(MenuItem item)_ abro el tab correspondiente vía _setCurrentItem(item)_
1. en _MainActivity_ implemento un objeto **ActionBarDrawerToggle**

![](https://1.bp.blogspot.com/-Bz8U2ydy0Ww/V1X5q90XdRI/AAAAAAAAAsY/LJyGvkDpzAkTSYIs-L_59yCcXYpNxcMjgCLcB/s320/NavigationDrawer.png)

***

## Un **Activity** independiente para el _juego_ propiamente dicho

1. agrego la clase de la **Activity** y su correspondiente **layout**
1. declaro la **Activity** en el _AndroidManifest.xml_
1. en **MainActivity**, lanzo la Activity del juego cuando se selecciona en el menu.
1. pongo en _res/drawable_ las imágenes para las fichas.
1. agrego el **RecyclerView** en los layout y la referencia en _build.gradle(Module:app)_

![](https://4.bp.blogspot.com/-9NLqLfeCfa0/V1X5qvTZ18I/AAAAAAAAAsI/9z92tFgUzfEyAlbrD29R-O1RBva1IlFwQCLcB/s1600/Jugar03.png)

***

# Niveles en uno de los **Fragment** del **ViewPager** incial

1. agrego un **RadioGroup** con un **RadioButton** por cada nivel
1. agrego un **Listener** para los **RadioButton**

![](https://4.bp.blogspot.com/-RDMTvB4d2AQ/V1X5q8Vug-I/AAAAAAAAAsQ/rg5oycEOcIIQNzfDCzc7Pa36jJ2K4lGfwCLcB/s1600/TabNiveles.png)

***

# Haigh Scores en uno de los **Fragment** del **ViewPager** incial

1. creo una clase helper que extienda **SQLiteOpenHelper**
1. creo una clase _Contract_ con el _Schema_ y las tablas [Define a Schema and Contract - developer.android.com](https://developer.android.com/training/basics/data-storage/databases.html#DefineContract)


![](https://4.bp.blogspot.com/-KzPYIx0wgkE/V1X5rfdLxMI/AAAAAAAAAso/5J0OE0wbg5QfvQ7htNO2G0vGd188fNa4QCLcB/s1600/records.png)

***

[Los gráficos con NinjaMock](https://ninjamock.com/)

[Los iconos con FLATICON](http://www.flaticon.es/)