# Connection

We can connect using I2C or SPI. SPI is the default and consumes less battery so we will use that. In case we wanted to use I2C, we would have to solder the connections in SJ1 and SJ2.

![SSD1306 connections](https://user-images.githubusercontent.com/32216320/96372900-778e8800-1169-11eb-992c-512c316f3678.jpeg)

The connections have to be done according to the macros defined:

```
#define OLED_MOSI (int8_t) D0
#define OLED_CLK (int8_t) D1
#define OLED_DC (int8_t) D2
#define OLED_RESET (int8_t) D3
#define OLED_CS (int8_t) D4
```

# Software

To ease the use of SSD1306 with the photon we can take advantage of some libraries that are provided by Adafruit.
Installing a library with the console or particle workbench is pretty straight forward:

```particle library add <library-name>```

This command adds the library to the `project.properties` file. Once the project is compiled in the cloud, it will take this libraries into account.

Another way to do it is to directly add the libraries in the project:

```particle library copy <library-name>```

This command will add the library to the project inside a folder called `libs`.

The libraries we need are available in the photon cloud but they are outdated, so we will use directly the source code. To work with the SSD1306 we need the following libraries:

* [Adafruit SSD1306](https://github.com/adafruit/Adafruit_SSD1306)
* [Adafruit GFX](https://github.com/adafruit/Adafruit-GFX-Library)
* [Adafruit BusIO](https://github.com/adafruit/Adafruit_BusIO)

To be able to use them with the particle system they need to have a specific structure, where all the headers and code is inside a `src` folder. Since they are not, we have to do some manual work to adapt them to the requirements.

Once all the libraries are correctly added to to the project, we can test if it works with a [small snippet](https://gist.github.com/DavidMarquezF/b984c38b8f3c96c5dee60469d9d1a14c).