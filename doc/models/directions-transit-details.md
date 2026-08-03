
# Directions Transit Details

Additional information that is not relevant for other modes of transportation.

*This model accepts additional fields of type Object.*

## Structure

`DirectionsTransitDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `arrival_stop` | [`DirectionsTransitStop`](../../doc/models/directions-transit-stop.md) | Optional | - |
| `arrival_time` | [`ArrivalTime`](../../doc/models/arrival-time.md) | Optional | - |
| `departure_stop` | [`DirectionsTransitStop`](../../doc/models/directions-transit-stop.md) | Optional | - |
| `departure_time` | [`DepartureTime`](../../doc/models/departure-time.md) | Optional | - |
| `headsign` | `String` | Optional | Specifies the direction in which to travel on this line, as it is marked on the vehicle or at the departure stop. This will often be the terminus station. |
| `headway` | `Integer` | Optional | Specifies the expected number of seconds between departures from the same stop at this time. For example, with a `headway` value of 600, you would expect a ten minute wait if you should miss your bus. |
| `line` | [`DirectionsTransitLine`](../../doc/models/directions-transit-line.md) | Optional | - |
| `num_stops` | `Integer` | Optional | The number of stops from the departure to the arrival stop. This includes the arrival stop, but not the departure stop. For example, if your directions involve leaving from Stop A, passing through stops B and C, and arriving at stop D, `num_stops` will return 3. |
| `trip_short_name` | `String` | Optional | The text that appears in schedules and sign boards to identify a transit trip to passengers. The text should uniquely identify a trip within a service day. For example, "538" is the `trip_short_name` of the Amtrak train that leaves San Jose, CA at 15:10 on weekdays to Sacramento, CA. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
directions_transit_details = DirectionsTransitDetails.new(
  arrival_stop: DirectionsTransitStop.new(
    location: Location.new(
      lat: 205.22,
      lng: 218.24,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    name: 'name8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  arrival_time: ArrivalTime.new(
    text: 'text4',
    value: 165.86,
    time_zone: 'time_zone6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  departure_stop: DirectionsTransitStop.new(
    location: Location.new(
      lat: 205.22,
      lng: 218.24,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    name: 'name4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  departure_time: DepartureTime.new(
    text: 'text0',
    value: 77.12,
    time_zone: 'time_zone2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  headsign: 'headsign4',
  trip_short_name: '538',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

