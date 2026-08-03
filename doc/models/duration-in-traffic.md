
# Duration in Traffic

*This model accepts additional fields of type Object.*

## Structure

`DurationInTraffic`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `text` | `String` | Required | String value. |
| `value` | `Float` | Required | Numeric value. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
duration_in_traffic = DurationInTraffic.new(
  text: 'text6',
  value: 178.58,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

