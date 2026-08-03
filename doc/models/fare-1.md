
# Fare 1

*This model accepts additional fields of type Object.*

## Structure

`Fare1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `currency` | `String` | Required | An [ISO 4217 currency code](https://en.wikipedia.org/wiki/ISO_4217) indicating the currency that the amount is expressed in. |
| `value` | `Float` | Required | The total fare amount, in the currency specified. |
| `text` | `String` | Required | The total fare amount, formatted in the requested language. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
fare1 = Fare1.new(
  currency: 'USD',
  value: 89.3,
  text: '$6.00',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

