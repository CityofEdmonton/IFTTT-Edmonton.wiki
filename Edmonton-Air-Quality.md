# Edmonton Air Quality
We include 2 triggers in this 1 page, since both are so similar. Data is pulled from the Government of Alberta's web service [here](https://data.environment.alberta.ca/Services/AirQualityV2/AQHIsource.svc/CommunityAQHIs).

<img src="https://i.imgur.com/RlUlfz0.jpg" height="60"/>

## Index
The Edmonton air quality index is a number from 0-10 that indicates how good the air quality is. When this value changes, IFTTT triggers an action.

## Risk
The Edmonton air quality risk is a word that describes the risk of breathing the air. Possible values are _Low_, _Moderate_ and _High_.

## Ingredients
These values are sent to the IFTTT action after triggering.

| Ingredient  | Description |
| ------------- | ------------- |
| CurrentAirQualityHealthIndex  | The current Current Air Quality Health Index  |
| HealthRisk  | The current Health Risk  |
| TodayAirQualityHealthIndex | AQHI forecast for today |
| TonightAirQualityHealthIndex | AQHI forecast for tonight |
| TomorrowAirQualityHealthIndex | AQHI forecast for tomorrow |
| CommunityName | Name of the Community. This is always _Edmonton_ |
| GeneralPopulationMessage | Message for the average citizen |
| AtRiskMessage | Message for citizens that are at risk for breathing issues |
| Color  | This is an old field, kept for posterity  |
| LightColor | The current color (HEX). Used to tune smart bulbs based on the AQHI |
| CreatedAt  | When the air quality change was first noticed  |