
# Nearest Roads Response

*This model accepts additional fields of type Object.*

## Structure

`NearestRoadsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `snapped_points` | [`Array[SnappedPoint]`](../../doc/models/snapped-point.md) | Optional | An array of snapped points. Sometimes containing several snapped points for the same point with differing placeId or location. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
nearest_roads_response = NearestRoadsResponse.new(
  snapped_points: [
    SnappedPoint.new(
      location: Location6.new(
        latitude: 194.62,
        longitude: 59.18,
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      place_id: 'placeId0',
      original_index: 33.24,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    SnappedPoint.new(
      location: Location6.new(
        latitude: 194.62,
        longitude: 59.18,
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      place_id: 'placeId0',
      original_index: 33.24,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

