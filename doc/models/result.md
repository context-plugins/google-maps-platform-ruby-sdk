
# Result

*This model accepts additional fields of type Object.*

## Structure

`Result`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `elevation` | `Float` | Optional | - |
| `resolution` | `Float` | Optional | - |
| `location` | [`Location`](../../doc/models/location.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
result = Result.new(
  elevation: 224.48,
  resolution: 35.9,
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
```

