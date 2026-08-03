
# Error Detail

*This model accepts additional fields of type Object.*

## Structure

`ErrorDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `m_type` | `String` | Optional | The type of error. |
| `message` | `String` | Optional | A short description of the error. |
| `reason` | `String` | Optional | A reason for the error. |
| `domain` | `String` | Optional | The domain in which the error occurred. |
| `metadata` | `Object` | Optional | Additional metadata about the error. |
| `field_violations` | [`Array[FieldViolation]`](../../doc/models/field-violation.md) | Optional | A list of field violations. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
error_detail = ErrorDetail.new(
  m_type: '@type4',
  message: 'API key not valid. Please pass a valid API key.',
  reason: 'badRequest',
  domain: 'global',
  metadata: { 'key1' => 'val1', 'key2' => 'val2' },
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

