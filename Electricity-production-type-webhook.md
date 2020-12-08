To obtain the electricity production type data we used the api offered [here](https://www.energidataservice.dk/tso-electricity/electricitybalancenonv). To get the data we desire we simply need to select the latest record. Since we can use SQL in the call, we just order by `HourUTC` and then limit the response to 1 record.

Still, this generates a fairly long JSON response, so to make it usable with the photon we've created a responseTemplate which gets the important values and separates them with a separator (in this case the separator is _~_).

```
{
    "event": "greenproduction",
    "url": "https://www.energidataservice.dk/proxy/api/datastore_search_sql?sql=SELECT%20*%20from%20%22electricitybalancenonv%22%20WHERE%20%22PriceArea%22%20=%20%27DK1%27%20ORDER%20BY%20%22HourUTC%22%20DESC%20LIMIT%201",
    "requestType": "GET",
    "noDefaults": false,
    "rejectUnauthorized": true,
    "responseTemplate": "{{#result}}\n{{#records}}\n{{_id}}~{{TotalLoad}}~{{OnshoreWindPower}}~{{OffshoreWindPower}}~{{Biomass}}~{{SolarPower}}~{{HydroPower}}~{{OtherRenewable}}\n{{/records}}\n{{/result}}"
}
```