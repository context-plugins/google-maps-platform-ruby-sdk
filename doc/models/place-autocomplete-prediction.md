
# Place Autocomplete Prediction

*This model accepts additional fields of type Object.*

## Structure

`PlaceAutocompletePrediction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `description` | `String` | Required | Contains the human-readable name for the returned result. For `establishment` results, this is usually the business name. This content is meant to be read as-is. Do not programmatically parse the formatted address. |
| `matched_substrings` | [`Array[PlaceAutocompleteMatchedSubstring]`](../../doc/models/place-autocomplete-matched-substring.md) | Required | A list of substrings that describe the location of the entered term in the prediction result text, so that the term can be highlighted if desired. |
| `place_id` | `String` | Optional | A textual identifier that uniquely identifies a place. To retrieve information about the place, pass this identifier in the placeId field of a Places API request. For more information about place IDs, see the [Place IDs](https://developers.google.com/maps/documentation/places/web-service/place-id) overview. |
| `reference` | `String` | Optional | See place_id. |
| `structured_formatting` | [`PlaceAutocompleteStructuredFormat`](../../doc/models/place-autocomplete-structured-format.md) | Required | - |
| `terms` | [`Array[PlaceAutocompleteTerm]`](../../doc/models/place-autocomplete-term.md) | Required | Contains an array of terms identifying each section of the returned description (a section of the description is generally terminated with a comma). Each entry in the array has a `value` field, containing the text of the term, and an `offset` field, defining the start position of this term in the description, measured in Unicode characters. |
| `types` | `Array[String]` | Optional | Contains an array of types that apply to this place. For example: `[ "political", "locality" ]` or `[ "establishment", "geocode", "beauty_salon" ]`. The array can contain multiple values. Learn more about [Place types](https://developers.google.com/maps/documentation/places/web-service/supported_types). |
| `distance_meters` | `Integer` | Optional | The straight-line distance in meters from the origin. This field is only returned for requests made with an `origin`. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
place_autocomplete_prediction = PlaceAutocompletePrediction.new(
  description: 'Paris, France',
  matched_substrings: [
    PlaceAutocompleteMatchedSubstring.new(
      length: 200.82,
      offset: 96.92,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  structured_formatting: PlaceAutocompleteStructuredFormat.new(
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
      ),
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
  ),
  terms: [
    PlaceAutocompleteTerm.new(
      value: 'value0',
      offset: 246.22,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  place_id: 'place_id6',
  reference: 'reference8',
  types: [
    'types1'
  ],
  distance_meters: 58,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

