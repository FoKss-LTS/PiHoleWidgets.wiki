### Pre-Requisites

- Java 17+
- Last version of Pihole.

### Configuration
The widget automatically sets its configuration to the default pi-hole local address if that doesn't work , open the configuration interface by right clicking on the widget then click on Settings.

![img_8.png](Readme_imgs/img_8.png)

Then input your controllers IP Address/Port and API Token, and click Apply.

###### Where to find the API TOKEN

![img.png](Readme_imgs/img.png)

![img_3.png](Readme_imgs/img_3.png)

![img_4.png](Readme_imgs/img_4.png)

###### Personalize your widget

You can set your Widget size or layout by accessing the Widget configuration panel in Settings (Restart needed).

![img_10.png](Readme_imgs/img_10.png)

### Running the widget

Exe is available for **Windows**, for other OS `Gradle run` the project, or you can package it to your needs using `gradle jpackage` or whatever tool suits you.

If you want to close Widget right-click on the Widget and a contextual menu will appear giving you the option to close it or update manually.

![img_9.png](Readme_imgs/img_9.png)