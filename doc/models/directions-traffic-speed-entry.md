
# Directions Traffic Speed Entry

*This model accepts additional fields of type Object.*

## Structure

`DirectionsTrafficSpeedEntry`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `speed_category` | `String` | Required | The current traffic/speed conditions on this portion of a path. |
| `offset_meters` | `Float` | Required | The offset along the path (in meters) up to which this speed category is valid. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
directions_traffic_speed_entry = DirectionsTrafficSpeedEntry.new(
  speed_category: 'speed_category2',
  offset_meters: 170.92,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

