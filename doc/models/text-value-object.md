
# Text Value Object

An object containing a numeric value and its formatted text representation.

*This model accepts additional fields of type Object.*

## Structure

`TextValueObject`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `text` | `String` | Required | String value. |
| `value` | `Float` | Required | Numeric value. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
text_value_object = TextValueObject.new(
  text: 'text2',
  value: 4.14,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

