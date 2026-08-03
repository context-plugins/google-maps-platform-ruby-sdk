
# Polyline

*This model accepts additional fields of type Object.*

## Structure

`Polyline`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `points` | `String` | Required | A single string representation of the polyline. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
polyline = Polyline.new(
  points: 'chnwEbderQ?XR@D?@?',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

