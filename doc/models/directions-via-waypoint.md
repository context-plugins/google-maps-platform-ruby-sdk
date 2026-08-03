
# Directions via Waypoint

*This model accepts additional fields of type Object.*

## Structure

`DirectionsViaWaypoint`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `location` | [`Location`](../../doc/models/location.md) | Optional | - |
| `step_index` | `Integer` | Optional | The index of the step containing the waypoint. |
| `step_interpolation` | `Float` | Optional | The position of the waypoint along the step's polyline, expressed as a ratio from 0 to 1. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
directions_via_waypoint = DirectionsViaWaypoint.new(
  location: Location.new(
    lat: 205.22,
    lng: 218.24,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  step_index: 196,
  step_interpolation: 219.1,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

