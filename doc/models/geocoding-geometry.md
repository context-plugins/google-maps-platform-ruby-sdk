
# Geocoding Geometry

An object describing the location.

*This model accepts additional fields of type Object.*

## Structure

`GeocodingGeometry`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `location` | [`Location`](../../doc/models/location.md) | Required | - |
| `bounds` | [`Bounds1`](../../doc/models/bounds-1.md) | Optional | - |
| `viewport` | [`Viewport`](../../doc/models/viewport.md) | Required | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
geocoding_geometry = GeocodingGeometry.new(
  location: Location.new(
    lat: 205.22,
    lng: 218.24,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  viewport: Viewport.new(
    northeast: Northeast.new(
      lat: 194.96,
      lng: 27.5,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    southwest: Southwest.new(
      lat: 1.22,
      lng: 166.24,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  bounds: Bounds1.new(
    northeast: Northeast.new(
      lat: 194.96,
      lng: 27.5,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    southwest: Southwest.new(
      lat: 1.22,
      lng: 166.24,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

