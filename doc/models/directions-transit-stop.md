
# Directions Transit Stop

*This model accepts additional fields of type Object.*

## Structure

`DirectionsTransitStop`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `location` | [`Location`](../../doc/models/location.md) | Required | - |
| `name` | `String` | Required | The name of the transit stop. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
directions_transit_stop = DirectionsTransitStop.new(
  location: Location.new(
    lat: 205.22,
    lng: 218.24,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  name: 'name2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

