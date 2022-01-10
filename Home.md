## Build 

1. have docker installed
2. clone this repo
3. add your stops to `stops`  (see the example file in /app)
   * one stop per line, of the form  Hxxxx,15 where
   * Hxxxx is _code_ of the stop, available from hsl.fi and physical stops
   * followed by the time it takes to get to the stop  
   * separated by a colon
4. edit `routes` (see the example file in /app) 
   * add one route per line    
5. `docker build -t tt .`

## Run

With default values:
`docker run tt`  
Wit parameters: 
`docker run tt some=parameter`

### Defaults
* show departures starting from now
* show departures from the next 15 minutes
* show max 5 entries per bus/train/tram/metro route
* routes and stops as listed in the respective files (`routes` and `stops`)
* use hsl api

### Parameters

#### start
* start=10
* in minutes
* the first shown departures depart at time now + start 
  * e.g. if invoking script at 13:00, start=15 would show departures from 13:15 onwards

#### stop
* stop=30
* in minutes
* the last departures shown depart at start time + stop
  * e.g. if first departures are shown from 13:15 onwards and stop=15, the departures would be shown until 13:30

#### departures
* departures=3
* maximum number of departures shown per route

#### routes
* routes=K,P,23,40,M1,M2
* names of bus/train/tram/metro lines
* comma-separated list, no spaces 

#### stops
* stops=H1234,10;H4321,15
* codes of stops and the time it takes to get to the stop
  * code = stop name in the `H1234` form, available form hsl.fi and physical stops 
* semi-colon-separated list, no spaces, stop code and time separated by comma
* use 0 if you don't want to ignore the distance to the stop
* **nb** does not work yet for stations with many stops sharing the same code like the central railway station 

#### endpoint
* url to the GraphQL API endpoint
* mostly useful if you for some reason run hsldevcom/opentripplanner locally