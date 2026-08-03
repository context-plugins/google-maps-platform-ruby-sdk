
# Geocoding Response

*This model accepts additional fields of type Object.*

## Structure

`GeocodingResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `plus_code` | [`PlusCode1`](../../doc/models/plus-code-1.md) | Optional | - |
| `results` | [`Array[GeocodingResult]`](../../doc/models/geocoding-result.md) | Required | - |
| `status` | [`GeocodingStatus`](../../doc/models/geocoding-status.md) | Required | - |
| `error_message` | `String` | Optional | A short description of the error. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
geocoding_response = GeocodingResponse.new(
  results: [
    GeocodingResult.new(
      address_components: [
        AddressComponent.new(
          long_name: 'Council of the City of Sydney',
          short_name: 'Sydney',
          types: [
            'administrative_area_level_2',
            'political'
          ],
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        )
      ],
      formatted_address: 'formatted_address8',
      geometry: Geometry1.new(
        location: Location.new(
          lat: 205.22,
          lng: 218.24,
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        viewport: Viewport.new(
          northeast: Northeast.new(
            lat: 194.96,
            lng: 27.5,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          southwest: Southwest.new(
            lat: 1.22,
            lng: 166.24,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        bounds: Bounds1.new(
          northeast: Northeast.new(
            lat: 194.96,
            lng: 27.5,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          southwest: Southwest.new(
            lat: 1.22,
            lng: 166.24,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      place_id: 'place_id0',
      types: [
        'types5',
        'types6',
        'types7'
      ],
      plus_code: PlusCode1.new(
        global_code: 'global_code4',
        compound_code: 'compound_code2',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      postcode_localities: [
        'postcode_localities9'
      ],
      partial_match: false,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  status: GeocodingStatus::ZERO_RESULTS,
  plus_code: PlusCode1.new(
    global_code: 'global_code4',
    compound_code: 'compound_code2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  error_message: 'Invalid request. Missing the `address`, `components`, `latlng` or `place_id` parameter.',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

