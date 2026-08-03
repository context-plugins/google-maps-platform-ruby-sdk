
# Nearest Roads Error

*This model accepts additional fields of type Object.*

## Structure

`NearestRoadsError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `Float` | Required | This is the same as the HTTP status of the response. |
| `message` | `String` | Required | A short description of the error. |
| `status` | `String` | Required | An error such as `INVALID_ARGUMENT`. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
nearest_roads_error = NearestRoadsError.new(
  code: 225.04,
  message: 'message6',
  status: 'status2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

