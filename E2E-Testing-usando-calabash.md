# E2E Testing usando calabash

Dentro de la estrategia de pruebas se hace uso de calabash para ejecución de pruebas e2e, el APK actual no cuenta con permisos de internet por lo cual ocurre un error de ejecución a la hora de ejecutar calabash

![](https://github.com/torrh/automation-testing-mileage/blob/master/AssetsReadme/small_error.png)

Debido a este inconveniente fue necesario hacer un proceso de ingeniería inversa sobre el APK y poder desempaquetar los assets y activar este permiso (<uses-permission android:name="android.permission.INTERNET" />) a través del AndroidManifest.xml usando la herramienta apktool

### Desempaquetar:

java -jar apktool.jar d com.evancharlton.mileage_3110.apk

### Empaquetar:

java -jar apktool.jar b com.evancharlton.mileage_3110

Hacemos uso de **UIAutomatorview** para inspeccionar los ids de la UI y facilitar la construcción de scripts.

![](https://github.com/torrh/automation-testing-mileage/blob/master/AssetsReadme/uiautomatorview.png)

### Creación y ejecución de steps en Calabash

Una vez generado los scripts de calabash para la ejecución de e2e, se ejecutaron los siguientes steps sobre el APK base:

[Script calabash](https://github.com/torrh/automation-testing-mileage/blob/master/features/my_first.feature)

