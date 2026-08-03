
# Place Autocomplete Term

*This model accepts additional fields of type Object.*

## Structure

`PlaceAutocompleteTerm`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `value` | `String` | Required | The text of the term. |
| `offset` | `Float` | Required | Defines the start position of this term in the description, measured in Unicode characters |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
place_autocomplete_term = PlaceAutocompleteTerm.new(
  value: 'value2',
  offset: 5.9,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

