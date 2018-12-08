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

En el siguiente video puede ver la ejecución de los steps en el apk base. Estos mismos escenarios fueron ejecutados 40 mutantes, a continuación un reporte de los errores encontrados:

[Ejecución de e2e con calabash](https://www.youtube.com/watch?v=1f-T1fk4NmU&feature=youtu.be)


| com.evancharlton.mileage-mutant2150  |
| ------------- |
| 12 scenarios (12 passed)  |
| 176 steps (176 passed)  |
| 1m59.618s  |
| No encontro bugs  |

| com.evancharlton.mileage-mutant1313  |
| ------------- |
| 12 scenarios (12 passed)  |
| 176 steps (176 passed)  |
| 1m59.618s  |
| No encontro bugs  |

| com.evancharlton.mileage-mutant1162  |
| ------------- |
| 12 scenarios (12 passed)  |
| 176 steps (176 passed)  |
| 1m59.431s  |
| No encontro bugs  |


| com.evancharlton.mileage-mutant1162  |
| ------------- |
| 12 scenarios (12 passed)  |
| 176 steps (176 passed)  |
| 1m59.431s  |
| No encontro bugs  |


| com.evancharlton.mileage-mutant4345  |
| ------------- |
| Failing Scenarios:
cucumber features/my_first.feature:46 # Scenario: As a valid user I can edit fillup |
| 12 scenarios (1 failed, 11 passed)  |
| 176 steps (1 failed, 9 skipped, 166 passed)  |
| 1m52.427s  |
| HTTPClient::KeepAliveDisconnected: Connection reset by peer @ io_fillbuf - fd:7  (HTTPClient::KeepAliveDisconnected) features/my_first.feature:50:in `Then I clear input field number 2'|


| com.evancharlton.mileage-mutant4450  |
| ------------- |
| 12 scenarios (12 passed)  |
| 176 steps (176 passed)  |
| 2m0.584s  |
| No encontro bugs  |

| com.evancharlton.mileage-mutant4194  |
| ------------- |
| Failing Scenarios:
cucumber features/my_first.feature:152 # Scenario: As a valid user I edit template service
cucumber features/my_first.feature:164 # Scenario: As a valid user I can save service
cucumber features/my_first.feature:186 # Scenario: As a valid user I can edit service |
| 12 scenarios (3 failed, 9 passed)  |
| 176 steps (3 failed, 13 skipped, 160 passed)  |
| 1m52.427s  |
| HTTPClient::KeepAliveDisconnected:  (HTTPClient::KeepAliveDisconnected)features/my_first.feature:160:in `Then I press view with id "save_btn"'|


| com.evancharlton.mileage-mutant4165  |
| ------------- |
| Failing Scenarios:
cucumber features/my_first.feature:144 # Scenario: As a valid user I can edit settings|
| 12 scenarios (1 failed, 11 passed)  |
| 176 steps (1 failed, 2 skipped, 173 passed)  |
| 2m9.319s  |
| Then I toggle checkbox number 1 /steps/check_box_steps.rb:1 map android.widget.CheckBox index:0, query failed because: java.util.concurrent.TimeoutException (RuntimeError) features/my_first.feature:148:in `Then I toggle checkbox number 1'|


| com.evancharlton.mileage-mutant4379  |
| ------------- |
| Failing Scenarios:
cucumber features/my_first.feature:31 # Scenario: As a valid user I can save fillup
cucumber features/my_first.feature:46 # Scenario: As a valid user I can edit fillup|
| 12 scenarios (2 failed, 10 passed)  |
| 176 steps (2 failed, 14 skipped, 160 passed)  |
| 1m53.822s  |
| When I press "History" # calabash-android-0.9.8/lib/calabashandroid/steps/press_button_steps.rb:17 Then I press list item number 1 # calabash-android-0.9.8/lib/calabash-android/steps/press_button_steps.rb:29 Warning: This predefined step is deprecated. HTTPClient::KeepAliveDisconnected:  (HTTPClient::KeepAliveDisconnected) features/my_first.feature:48:in `Then I press list item number 1'|


| com.evancharlton.mileage-mutant4158  |
| ------------- |
| Failing Scenarios:
cucumber features/my_first.feature:3 # Scenario: As a valid user I create new vehicle type
cucumber features/my_first.feature:17 # Scenario: As a valid user I create new vehicle type
cucumber features/my_first.feature:31 # Scenario: As a valid user I can save fillup
cucumber features/my_first.feature:46 # Scenario: As a valid user I can edit fillup
cucumber features/my_first.feature:61 # Scenario: As a valid user I can create vehicle
cucumber features/my_first.feature:84 # Scenario: As a valid user I can create Motocicleta
cucumber features/my_first.feature:107 # Scenario: As a valid user I can create Bicicleta
cucumber features/my_first.feature:129 # Scenario: As a valid user I can edit vehicle
cucumber features/my_first.feature:144 # Scenario: As a valid user I can edit settings
cucumber features/my_first.feature:152 # Scenario: As a valid user I edit template service
cucumber features/my_first.feature:164 # Scenario: As a valid user I can save service
cucumber features/my_first.feature:186 # Scenario: As a valid user I can edit service |
| 12 scenarios (12 failed)  |
| 176 steps (12 failed, 164 skipped)  |
| 6m35.413s  |
| When I press "Vehicles"                              # calabash-android-0.9.8/lib/calabash-android/steps/press_button_steps.rb:17 Timeout waiting for elements: * marked:'Vehicles' (Calabash::Android::WaitHelpers::WaitError) features/my_first.feature:4:in `When I press "Vehicles"' |


| com.evancharlton.mileage-mutant3675  |
| ------------- |
| 12 scenarios (12 passed)  |
| 176 steps (176 passed)  |
| 1m59.640s  |
| No encontro bugs  |


| com.evancharlton.mileage-mutant4399  |
| ------------- |
| 12 scenarios (12 passed)  |
| 176 steps (176 passed)  |
| 1m59.149s  |
| No encontro bugs  |


| com.evancharlton.mileage-mutant4014  |
| ------------- |
| 12 scenarios (12 passed)  |
| 176 steps (176 passed)  |
| 2m25.943s  |
| No encontro bugs  |


| com.evancharlton.mileage-mutant4399  |
| ------------- |
| 12 scenarios (12 passed)  |
| 176 steps (176 passed)  |
| 1m59.149s |
| No encontro bugs  |


| com.evancharlton.mileage-mutant4169  |
| ------------- |
| 12 scenarios (12 passed)  |
| 176 steps (176 passed)  |
| 1m59.520s |
| No encontro bugs  |


| com.evancharlton.mileage-mutant4335  |
| ------------- |
| Failing Scenarios:
cucumber features/my_first.feature:152 # Scenario: As a valid user I edit template service
cucumber features/my_first.feature:164 # Scenario: As a valid user I can save service
cucumber features/my_first.feature:186 # Scenario: As a valid user I can edit service  |
| 12 scenarios (3 failed, 9 passed)  |
| 3m10.771s  |
| Then I press view with id "empty_edit_templates" # calabash-android-0.9.8/lib/calabash-android/steps/press_button_steps.rb:13 Timeout waiting for elements: * id:'empty_edit_templates' (Calabash::Android::WaitHelpers::WaitError) features/my_first.feature:156:in `Then I press view with id "empty_edit_templates"'|


| com.evancharlton.mileage-mutant4042  |
| ------------- |
| 12 scenarios (12 passed)  |
| 176 steps (176 passed)  |
| 2m15.834s |
| No encontro bugs  |


| com.evancharlton.mileage-mutant4317  |
| ------------- |
| 12 scenarios (12 passed)  |
| 176 steps (176 passed)  |
| 1m59.499s |
| No encontro bugs  |


| com.evancharlton.mileage-mutant12  |
| ------------- |
| 12 scenarios (12 passed)  |
| 176 steps (176 passed)  |
| 1m58.081s |
| No encontro bugs  |


| com.evancharlton.mileage-mutant4268  |
| ------------- |
| Failing Scenarios:
cucumber features/my_first.feature:31 # Scenario: As a valid user I can save fillup
cucumber features/my_first.feature:46 # Scenario: As a valid user I can edit fillup  |
| 12 scenarios (2 failed, 10 passed)  |
| 2m1.072s  |
| Then I press "History"                                          # calabash-android-0.9.8/lib/calabash-android/steps/press_button_steps.rb:17 HTTPClient::KeepAliveDisconnected:  (HTTPClient::KeepAliveDisconnected) features/my_first.feature:42:in `Then I press "History"'|


| com.evancharlton.mileage-mutant3993  |
| ------------- |
| 12 scenarios (12 passed)  |
| 176 steps (176 passed)  |
| 2m28.666s |
| No encontro bugs  |


| com.evancharlton.mileage-mutant4391  |
| ------------- |
| 12 scenarios (12 passed)  |
| 176 steps (176 passed)  |
| 1m58.989s |
| No encontro bugs  |


| com.evancharlton.mileage-mutant4056  |
| ------------- |
| 12 scenarios (12 passed)  |
| 176 steps (176 passed)  |
| 2m1.304s |
| No encontro bugs  |


| com.evancharlton.mileage-mutant4454  |
| ------------- |
| 12 scenarios (12 passed)  |
| 176 steps (176 passed)  |
| 1m59.566s |
| No encontro bugs  |


| com.evancharlton.mileage-mutant4063  |
| ------------- |
| Failing Scenarios:
cucumber features/my_first.feature:31 # Scenario: As a valid user I can save fillup
cucumber features/my_first.feature:46 # Scenario: As a valid user I can edit fillup |
| 12 scenarios (2 failed, 10 passed) |
| 176 steps (2 failed, 14 skipped, 160 passed)  |
| 1m52.465s |
|  Then I press view with id "save_btn"                            # calabash-android-0.9.8/lib/calabash-android/steps/press_button_steps.rb:13 HTTPClient::KeepAliveDisconnected: Connection reset by peer @ io_fillbuf - fd:8  (HTTPClient::KeepAliveDisconnected)features/my_first.feature:41:in `Then I press view with id "save_btn"'|


| com.evancharlton.mileage-mutant4029  |
| ------------- |
| 12 scenarios (12 passed)  |
| 176 steps (176 passed)  |
| 1m57.890s |
| No encontro bugs  |


| com.evancharlton.mileage-mutant4  |
| ------------- |
| 12 scenarios (12 passed)  |
| 176 steps (176 passed)  |
| 1m59.677s |
| No encontro bugs  |


| com.evancharlton.mileage-mutant70  |
| ------------- |
| 12 scenarios (12 passed)  |
| 176 steps (176 passed)  |
| 1m58.456s |
| No encontro bugs  |


| com.evancharlton.mileage-mutant448  |
| ------------- |
| Failing Scenarios:
cucumber features/my_first.feature:3 # Scenario: As a valid user I create new vehicle type
cucumber features/my_first.feature:17 # Scenario: As a valid user I create new vehicle type
cucumber features/my_first.feature:31 # Scenario: As a valid user I can save fillup
cucumber features/my_first.feature:46 # Scenario: As a valid user I can edit fillup
cucumber features/my_first.feature:61 # Scenario: As a valid user I can create vehicle
cucumber features/my_first.feature:84 # Scenario: As a valid user I can create Motocicleta
cucumber features/my_first.feature:107 # Scenario: As a valid user I can create Bicicleta
cucumber features/my_first.feature:129 # Scenario: As a valid user I can edit vehicle
cucumber features/my_first.feature:164 # Scenario: As a valid user I can save service
cucumber features/my_first.feature:186 # Scenario: As a valid user I can edit service |
| 12 scenarios (10 failed, 2 passed)  |
| 176 steps (10 failed, 19 skipped, 147 passed)  |
| 2m27.947s |
| Then I press view with id "save_btn"                 # calabash-android-0.9.8/lib/calabash-android/steps/press_button_steps.rb:13 HTTPClient::KeepAliveDisconnected: Connection reset by peer @ io_fillbuf - fd:8  (HTTPClient::KeepAliveDisconnected)features/my_first.feature:14:in `Then I press view with id "save_btn"'  |


| com.evancharlton.mileage-mutant2008  |
| ------------- |
| Failing Scenarios:
cucumber features/my_first.feature:31 # Scenario: As a valid user I can save fillup
cucumber features/my_first.feature:46 # Scenario: As a valid user I can edit fillup  |
| 12 scenarios (2 failed, 10 passed)  |
| 176 steps (2 failed, 13 skipped, 161 passed)  |
| 2m0.086s |
| Then I press "History"                                          # calabash-android-0.9.8/lib/calabash-android/steps/press_button_steps.rb:17 HTTPClient::KeepAliveDisconnected:  (HTTPClient::KeepAliveDisconnected) features/my_first.feature:42:in `Then I press "History"' |


| com.evancharlton.mileage-mutant2985  |
| ------------- |
| Failing Scenarios:
cucumber features/my_first.feature:31 # Scenario: As a valid user I can save fillup
cucumber features/my_first.feature:46 # Scenario: As a valid user I can edit fillup  |
| 12 scenarios (2 failed, 10 passed)  |
| 176 steps (2 failed, 13 skipped, 161 passed)  |
| 1m52.700s |
| Then I press "History"                                          # calabash-android-0.9.8/lib/calabash-android/steps/press_button_steps.rb:17 HTTPClient::KeepAliveDisconnected:  (HTTPClient::KeepAliveDisconnected)features/my_first.feature:42:in `Then I press "History"'|


| com.evancharlton.mileage-mutant3604  |
| ------------- |
| 12 scenarios (12 passed)  |
| 176 steps (176 passed)  |
| 1m59.748s |
| No encontro bugs  |


| com.evancharlton.mileage-mutant3818  |
| ------------- |
| 12 scenarios (12 passed)  |
| 176 steps (176 passed)  |
| 2m27.171s |
| No encontro bugs  |


| com.evancharlton.mileage-mutant4172  |
| ------------- |
| Failing Scenarios:
cucumber features/my_first.feature:3 # Scenario: As a valid user I create new vehicle type
cucumber features/my_first.feature:17 # Scenario: As a valid user I create new vehicle type
cucumber features/my_first.feature:61 # Scenario: As a valid user I can create vehicle
cucumber features/my_first.feature:84 # Scenario: As a valid user I can create Motocicleta
cucumber features/my_first.feature:152 # Scenario: As a valid user I edit template service
cucumber features/my_first.feature:164 # Scenario: As a valid user I can save service
cucumber features/my_first.feature:186 # Scenario: As a valid user I can edit service |
| 12 scenarios (7 failed, 5 passed)  |
| 176 steps (7 failed, 78 skipped, 91 passed)  |
| 4m53.995s |
| Then I press "Edit vehicle types"                  # calabash-android-0.9.8/lib/calabash-android/steps/press_button_steps.rb:17 Timeout waiting for elements: * marked:'Edit vehicle types' (Calabash::Android::WaitHelpers::WaitError) features/my_first.feature:20:in `Then I press "Edit vehicle types"'  |


| com.evancharlton.mileage-mutant2707  |
| ------------- |
| Failing Scenarios:
cucumber features/my_first.feature:3 # Scenario: As a valid user I create new vehicle type
cucumber features/my_first.feature:17 # Scenario: As a valid user I create new vehicle type
cucumber features/my_first.feature:31 # Scenario: As a valid user I can save fillup
cucumber features/my_first.feature:46 # Scenario: As a valid user I can edit fillup
cucumber features/my_first.feature:61 # Scenario: As a valid user I can create vehicle
cucumber features/my_first.feature:84 # Scenario: As a valid user I can create Motocicleta
cucumber features/my_first.feature:107 # Scenario: As a valid user I can create Bicicleta
cucumber features/my_first.feature:129 # Scenario: As a valid user I can edit vehicle
cucumber features/my_first.feature:144 # Scenario: As a valid user I can edit settings
cucumber features/my_first.feature:152 # Scenario: As a valid user I edit template service
cucumber features/my_first.feature:164 # Scenario: As a valid user I can save service
cucumber features/my_first.feature:186 # Scenario: As a valid user I can edit service |
| 12 scenarios (12 failed)  |
| 176 steps (176 skipped)  |
| 0m21.712s |
| HTTPClient::KeepAliveDisconnected: Connection reset by peer @ io_fillbuf - fd:8  (HTTPClient::KeepAliveDisconnected) ./features/support/app_life_cycle_hooks.rb:5:in `Before'  |


| com.evancharlton.mileage-mutant3050  |
| ------------- |
| 12 scenarios (12 passed)  |
| 176 steps (176 passed)  |
| 2m0.384s |
| No encontro bugs  |


| com.evancharlton.mileage-mutant3662  |
| ------------- |
| 12 scenarios (12 passed)  |
| 176 steps (176 passed)  |
| 2m0.104s |
| No encontro bugs  |


| com.evancharlton.mileage-mutant4444  |
| ------------- |
| Failing Scenarios:
cucumber features/my_first.feature:164 # Scenario: As a valid user I can save service
cucumber features/my_first.feature:186 # Scenario: As a valid user I can edit service  |
| 12 scenarios (2 failed, 10 passed)  |
| 176 steps (2 failed, 27 skipped, 147 passed)  |
| 2m15.966s |
| Then I press view with id "empty_add_interval"                  # calabash-android-0.9.8/lib/calabash-android/steps/press_button_steps.rb:13 HTTPClient::KeepAliveDisconnected: Connection reset by peer @ io_fillbuf - fd:7  (HTTPClient::KeepAliveDisconnected) features/my_first.feature:168:in `Then I press view with id "empty_add_interval"'  |


| com.evancharlton.mileage-mutant4018  |
| ------------- |
| 12 scenarios (12 passed)  |
| 176 steps (176 passed)  |
| 2m3.215s |
| No encontro bugs  |


| com.evancharlton.mileage-mutant3958  |
| ------------- |
| 12 scenarios (12 passed)  |
| 176 steps (176 passed)  |
| 1m57.706s |
| No encontro bugs  |


| com.evancharlton.mileage-mutant21  |
| ------------- |
| 12 scenarios (12 passed)  |
| 176 steps (176 passed)  |
| 2m0.033s |
| No encontro bugs  |


| com.evancharlton.mileage-mutant50  |
| ------------- |
| 12 scenarios (12 passed)  |
| 176 steps (176 passed)  |
| 1m59.682s |
| No encontro bugs  |



**Una vez se concluyen las pruebas de e2e con calabash sobre 40 APks, se determinar que 14 mutantes fueron encontrados.**



















  

    












