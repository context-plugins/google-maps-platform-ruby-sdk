
# Geocoding Result

*This model accepts additional fields of type Object.*

## Structure

`GeocodingResult`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `address_components` | [`Array[AddressComponent]`](../../doc/models/address-component.md) | Required | An array containing the separate components applicable to this address. |
| `formatted_address` | `String` | Required | The human-readable address of this location. |
| `geometry` | [`Geometry1`](../../doc/models/geometry-1.md) | Required | - |
| `place_id` | `String` | Required | A unique identifier that can be used with other Google APIs. For example, you can use the `place_id` in a Places API request to get details of a local business, such as phone number, opening hours, user reviews, and more. See the [place ID overview](https://developers.google.com/places/place-id). |
| `plus_code` | [`PlusCode1`](../../doc/models/plus-code-1.md) | Optional | - |
| `types` | `Array[String]` | Required | The `types[]` array indicates the type of the returned result. This array contains a set of zero or more tags identifying the type of feature returned in the result. For example, a geocode of "Chicago" returns "locality" which indicates that "Chicago" is a city, and also returns "political" which indicates it is a political entity. |
| `postcode_localities` | `Array[String]` | Optional | An array denoting all the localities contained in a postal code. This is only present when the result is a postal code that contains multiple localities. |
| `partial_match` | `TrueClass \| FalseClass` | Optional | Indicates that the geocoder did not return an exact match for the original request, though it was able to match part of the requested address. You may wish to examine the original request for misspellings and/or an incomplete address.<br><br>Partial matches most often occur for street addresses that do not exist within the locality you pass in the request. Partial matches may also be returned when a request matches two or more locations in the same locality. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
geocoding_result = GeocodingResult.new(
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
  formatted_address: 'formatted_address4',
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
  place_id: 'place_id6',
  types: [
    'types1',
    'types2',
    'types3'
  ],
  plus_code: PlusCode1.new(
    global_code: 'global_code4',
    compound_code: 'compound_code2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  postcode_localities: [
    'postcode_localities5'
  ],
  partial_match: false,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

