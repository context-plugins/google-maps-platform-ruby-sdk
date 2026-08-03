
# Elevation Result

*This model accepts additional fields of type Object.*

## Structure

`ElevationResult`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `elevation` | `Float` | Required | The elevation of the location in meters. |
| `resolution` | `Float` | Optional | The value indicating the maximum distance between data points from which the elevation was interpolated, in meters. This property will be missing if the resolution is not known. Note that elevation data becomes more coarse (larger resolution values) when multiple points are passed. To obtain the most accurate elevation value for a point, it should be queried independently. |
| `location` | [`Location`](../../doc/models/location.md) | Required | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
elevation_result = ElevationResult.new(
  elevation: 137.04,
  location: Location.new(
    lat: 205.22,
    lng: 218.24,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  resolution: 204.46,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

