
# Place Autocomplete Structured Format

*This model accepts additional fields of type Object.*

## Structure

`PlaceAutocompleteStructuredFormat`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `main_text` | `String` | Required | Contains the main text of a prediction, usually the name of the place. |
| `main_text_matched_substrings` | [`Array[PlaceAutocompleteMatchedSubstring]`](../../doc/models/place-autocomplete-matched-substring.md) | Required | Contains an array with `offset` value and `length`. These describe the location of the entered term in the prediction result text, so that the term can be highlighted if desired. |
| `secondary_text` | `String` | Optional | Contains the secondary text of a prediction, usually the location of the place. |
| `secondary_text_matched_substrings` | [`Array[PlaceAutocompleteMatchedSubstring]`](../../doc/models/place-autocomplete-matched-substring.md) | Optional | Contains an array with `offset` value and `length`. These describe the location of the entered term in the prediction result text, so that the term can be highlighted if desired. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
place_autocomplete_structured_format = PlaceAutocompleteStructuredFormat.new(
  main_text: 'main_text6',
  main_text_matched_substrings: [
    PlaceAutocompleteMatchedSubstring.new(
      length: 174.72,
      offset: 22.62,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  secondary_text: 'secondary_text2',
  secondary_text_matched_substrings: [
    PlaceAutocompleteMatchedSubstring.new(
      length: 26.26,
      offset: 178.36,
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

