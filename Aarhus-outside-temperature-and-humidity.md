To get the outside temperature and humidity we use current weather by [OpenWeatherMap API](https://openweathermap.org/current). It allows us to get the current weather from the cities around the world. For this example we chose Aarhus. 

For the API to use, we need to create a free account and obtain API key.

As a method of choosing city, I used Aarhus' city ID, which is `2624652`. 
```
https://api.openweathermap.org/data/2.5/weather?id=2624652&appid={{INSERT YOUR API KEY HERE}}&units=metric
```

It can be tricky to find the ID of the city you want to retrieve data about, but there is a option to choose district by a zipcode followed up with country code, e.g. `8200, DK` for Aarhus N.
```
https://api.openweathermap.org/data/2.5/weather?zip=8200,DK&appid={{INSERT YOUR API KEY HERE}}&units=metric
```

***


To get the data into our Photon, I have created Particle webhook with JSON response template:
```
{
    "event": "temperatureAarhus",
    "url": "https://api.openweathermap.org/data/2.5/weather?id=2624652&appid={{INSERT YOUR API KEY HERE}}&units=metric",
    "requestType": "GET",
    "noDefaults": true,
    "rejectUnauthorized": true,
    "responseTemplate": "{{#main}}{{humidity}}~{{temp}}~{{/main}}"
}
```