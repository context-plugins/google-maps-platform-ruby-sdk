
# Snap to Roads Response

*This model accepts additional fields of type Object.*

## Structure

`SnapToRoadsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `snapped_points` | [`Array[SnappedPoint]`](../../doc/models/snapped-point.md) | Optional | An array of snapped points. |
| `warning_message` | `String` | Optional | A string containing a user-visible warning. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
snap_to_roads_response = SnapToRoadsResponse.new(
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
  warning_message: 'warningMessage6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

