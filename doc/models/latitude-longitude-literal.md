
# Latitude Longitude Literal

An object describing a specific location with Latitude and Longitude in decimal degrees.

*This model accepts additional fields of type Object.*

## Structure

`LatitudeLongitudeLiteral`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `latitude` | `Float` | Required | Latitude in decimal degrees |
| `longitude` | `Float` | Required | Longitude in decimal degrees |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
latitude_longitude_literal = LatitudeLongitudeLiteral.new(
  latitude: 37.54,
  longitude: 216.26,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

