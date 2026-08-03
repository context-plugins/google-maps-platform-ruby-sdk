
# Error Object

*This model accepts additional fields of type Object.*

## Structure

`ErrorObject`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `Float` | Required | This is the same as the HTTP status of the response. |
| `message` | `String` | Required | A short description of the error. |
| `errors` | [`Array[ErrorDetail]`](../../doc/models/error-detail.md) | Required | A list of errors which occurred. Each error contains an identifier for the type of error and a short description. |
| `status` | `String` | Optional | A status code that indicates the error type. |
| `details` | [`Array[ErrorDetail]`](../../doc/models/error-detail.md) | Optional | Additional details about the error. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
error_object = ErrorObject.new(
  code: 17.78,
  message: 'message0',
  errors: [
    ErrorDetail.new(
      m_type: '@type2',
      message: 'API key not valid. Please pass a valid API key.',
      reason: 'badRequest',
      domain: 'global',
      metadata: { 'key1' => 'val1', 'key2' => 'val2' },
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  status: 'status8',
  details: [
    ErrorDetail.new(
      m_type: '@type2',
      message: 'message0',
      reason: 'reason6',
      domain: 'domain6',
      metadata: { 'key1' => 'val1', 'key2' => 'val2' },
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    ErrorDetail.new(
      m_type: '@type2',
      message: 'message0',
      reason: 'reason6',
      domain: 'domain6',
      metadata: { 'key1' => 'val1', 'key2' => 'val2' },
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

