# Progress November 3rd
for more info see commit [cd90fd14eb53cf73c43a75f08bb34e2ef44ebf91](https://github.com/DavidMarquezF/IOTGreenHeating/commit/cd90fd14eb53cf73c43a75f08bb34e2ef44ebf91)


## Wire connections
![new connections](https://user-images.githubusercontent.com/71066661/97986445-fd513b00-1dd9-11eb-828d-88276fe9da94.jpg)

## Code update

Using PietteTech_DHT library we added reading data from temperature sensor to the code and now we can display them.

The delay between API calls was increased to 15s

```
#define OLED_MOSI (int8_t) D0
#define OLED_CLK (int8_t) D1
#define OLED_DC (int8_t) D2
#define OLED_RESET (int8_t) D3
#define OLED_CS (int8_t) D4

#define DHTTYPE  DHT22
#define DHTPIN   D5
```