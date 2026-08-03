
# Places Query Autocomplete Response

*This model accepts additional fields of type Object.*

## Structure

`PlacesQueryAutocompleteResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `predictions` | [`Array[PlaceAutocompletePrediction]`](../../doc/models/place-autocomplete-prediction.md) | Required | Contains an array of predictions. |
| `status` | [`PlacesAutocompleteStatus`](../../doc/models/places-autocomplete-status.md) | Required | - |
| `error_message` | `String` | Optional | When the service returns a status code other than `OK`, there may be an additional `error_message` field within the response object. This field contains more detailed information about thereasons behind the given status code. This field is not always returned, and its content is subject to change. |
| `info_messages` | `Array[String]` | Optional | When the service returns additional information about the request specification, there may be an additional `info_messages` field within the response object. This field is only returned for successful requests. It may not always be returned, and its content is subject to change. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
places_query_autocomplete_response = PlacesQueryAutocompleteResponse.new(
  predictions: [
    PlaceAutocompletePrediction.new(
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
      place_id: 'place_id8',
      reference: 'reference6',
      types: [
        'types7',
        'types8',
        'types9'
      ],
      distance_meters: 202,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  status: PlacesAutocompleteStatus::INVALID_REQUEST,
  error_message: 'error_message8',
  info_messages: [
    'info_messages2',
    'info_messages3',
    'info_messages4'
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

