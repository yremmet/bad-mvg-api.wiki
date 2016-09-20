## MVG API Description
In general the API returns a text repsonse which it claims to be JSON. But it is a a text response containing multiple JSON-arrays separated by newlines.
### MVG Base URL:
`http://ura.itcs.mvg-mainz.de/interfaces/ura/instant_V1`

### Query Parameter
- `ReturnList`
- `StopAlso`
- `stopId`
- `TripId`

## Responses
The first value of an "array" is used to differentiate the different response-types. 
|ID| Description
| 4| Api Version and Server-Timestamp in all requests `[4, Version, Timestamp]`
| 0| Stations with different attributes depending on request
| 1 | 
| 2 | 
| 3 | Basedata Version telling the apps to update messages or station data  
 


