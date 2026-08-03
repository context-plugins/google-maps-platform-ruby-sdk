
# Duration

*This model accepts additional fields of type Object.*

## Structure

`Duration`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `text` | `String` | Required | String value. |
| `value` | `Float` | Required | Numeric value. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
duration = Duration.new(
  text: 'text6',
  value: 224.48,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

