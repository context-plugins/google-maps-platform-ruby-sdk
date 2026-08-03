
# Place Autocomplete Matched Substring

*This model accepts additional fields of type Object.*

## Structure

`PlaceAutocompleteMatchedSubstring`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `length` | `Float` | Required | Length of the matched substring in the prediction result text. |
| `offset` | `Float` | Required | Start location of the matched substring in the prediction result text. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
place_autocomplete_matched_substring = PlaceAutocompleteMatchedSubstring.new(
  length: 118.06,
  offset: 14.16,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

