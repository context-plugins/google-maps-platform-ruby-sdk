
# Bounds

A rectangle in geographical coordinates from points at the southwest and northeast corners.

*This model accepts additional fields of type Object.*

## Structure

`Bounds`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `northeast` | [`Northeast`](../../doc/models/northeast.md) | Required | - |
| `southwest` | [`Southwest`](../../doc/models/southwest.md) | Required | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
bounds = Bounds.new(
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
)
```

