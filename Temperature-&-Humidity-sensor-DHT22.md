# Connection

The wire connection is done accordingly to the connection presented on [this](https://github.com/eliteio/PietteTech_DHT) page.

![DHT22 connections](https://user-images.githubusercontent.com/71066661/96481219-8a718d00-123b-11eb-8ddf-922fbecfa440.jpg)

The connection have to be done according to the macro defined (here we are using D3 pin for getting the sensor output). We also have to specify type of the sensor using, in this case DHT22:

```
#define DHTTYPE  DHT22
#define DHTPIN   D3
```

# Software

For communicating with the sensor we will use updated PietteTech_DHT [library](https://github.com/eliteio/PietteTech_DHT), now developed by ScruffR.

Simple program using this library can be found at the GitHub repository of the updated DHT library in this [source file](https://github.com/eliteio/PietteTech_DHT/blob/master/examples/DHT_simple/DHT_simple.ino)

# Example of Serial output

![Serial output DHT22](https://user-images.githubusercontent.com/71066661/96486373-1a640680-123d-11eb-932c-35e75a33ae5c.png)