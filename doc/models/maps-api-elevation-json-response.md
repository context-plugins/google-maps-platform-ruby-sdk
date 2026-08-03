
# Maps Api Elevation Json Response

*This model accepts additional fields of type Object.*

## Structure

`MapsApiElevationJsonResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `error_message` | `String` | Optional | When the service returns a status code other than `OK<`, there may be an additional `error_message` field within the response object. This field contains more detailed information about thereasons behind the given status code. This field is not always returned, and its content is subject to change. |
| `status` | [`ElevationStatus`](../../doc/models/elevation-status.md) | Required | - |
| `results` | [`Array[Result]`](../../doc/models/result.md) | Required | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
maps_api_elevation_json_response = MapsApiElevationJsonResponse.new(
  status: ElevationStatus::UNKNOWN_ERROR,
  results: [
    Result.new(
      elevation: 164.98,
      resolution: 23.6,
      location: Location.new(
        lat: 205.22,
        lng: 218.24,
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  error_message: 'Invalid request. Invalid \'locations\' parameter.',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

