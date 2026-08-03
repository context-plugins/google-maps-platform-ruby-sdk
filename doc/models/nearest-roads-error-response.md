
# Nearest Roads Error Response

*This model accepts additional fields of type Object.*

## Structure

`NearestRoadsErrorResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `error` | [`NearestRoadsError`](../../doc/models/nearest-roads-error.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
nearest_roads_error_response = NearestRoadsErrorResponse.new(
  error: NearestRoadsError.new(
    code: 238.32,
    message: 'message4',
    status: 'status6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

