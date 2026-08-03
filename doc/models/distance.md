
# Distance

*This model accepts additional fields of type Object.*

## Structure

`Distance`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `text` | `String` | Required | String value. |
| `value` | `Float` | Required | Numeric value. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
distance = Distance.new(
  text: 'text0',
  value: 142.22,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

