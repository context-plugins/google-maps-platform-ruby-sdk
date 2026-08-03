
# Start Location

*This model accepts additional fields of type Object.*

## Structure

`StartLocation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `lat` | `Float` | Required | Latitude in decimal degrees |
| `lng` | `Float` | Required | Longitude in decimal degrees |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
start_location = StartLocation.new(
  lat: 108.44,
  lng: 59.02,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

