
# Location 6

*This model accepts additional fields of type Object.*

## Structure

`Location6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `latitude` | `Float` | Required | Latitude in decimal degrees |
| `longitude` | `Float` | Required | Longitude in decimal degrees |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
location6 = Location6.new(
  latitude: 248.24,
  longitude: 5.56,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

