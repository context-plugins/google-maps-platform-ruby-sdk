
# Field Violation

*This model accepts additional fields of type Object.*

## Structure

`FieldViolation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `field` | `String` | Required | The name of the invalid field. |
| `description` | `String` | Required | A short description of the error. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
field_violation = FieldViolation.new(
  field: 'field0',
  description: 'description6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

