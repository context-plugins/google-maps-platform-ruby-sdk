
# Northeast

*This model accepts additional fields of type Object.*

## Structure

`Northeast`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `lat` | `Float` | Required | Latitude in decimal degrees |
| `lng` | `Float` | Required | Longitude in decimal degrees |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
northeast = Northeast.new(
  lat: 194.96,
  lng: 27.5,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

