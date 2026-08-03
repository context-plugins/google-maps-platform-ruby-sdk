
# Southwest

*This model accepts additional fields of type Object.*

## Structure

`Southwest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `lat` | `Float` | Required | Latitude in decimal degrees |
| `lng` | `Float` | Required | Longitude in decimal degrees |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
southwest = Southwest.new(
  lat: 1.22,
  lng: 166.24,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

