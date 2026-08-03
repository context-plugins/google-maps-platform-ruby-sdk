
# Lat Lng Literal

An object describing a specific location with Latitude and Longitude in decimal degrees.

*This model accepts additional fields of type Object.*

## Structure

`LatLngLiteral`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `lat` | `Float` | Required | Latitude in decimal degrees |
| `lng` | `Float` | Required | Longitude in decimal degrees |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
lat_lng_literal = LatLngLiteral.new(
  lat: 96.5,
  lng: 70.96,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

