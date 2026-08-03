
# Places Find Place from Text Response

*This model accepts additional fields of type Object.*

## Structure

`PlacesFindPlaceFromTextResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `candidates` | [`Array[Place]`](../../doc/models/place.md) | Required | Contains an array of Place candidates.<br><br><div class="caution">Place Search requests return a subset of the fields that are returned by Place Details requests. If the field you want is not returned by Place Search, you can use Place Search to get a place_id, then use that Place ID to make a Place Details request.</div><br> |
| `status` | [`PlacesSearchStatus`](../../doc/models/places-search-status.md) | Required | - |
| `error_message` | `String` | Optional | When the service returns a status code other than `OK<`, there may be an additional `error_message` field within the response object. This field contains more detailed information about thereasons behind the given status code. This field is not always returned, and its content is subject to change. |
| `info_messages` | `Array[String]` | Optional | When the service returns additional information about the request specification, there may be an additional `info_messages` field within the response object. This field is only returned for successful requests. It may not always be returned, and its content is subject to change. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
places_find_place_from_text_response = PlacesFindPlaceFromTextResponse.new(
  candidates: [
    Place.new(
      address_components: [
        AddressComponent.new(
          long_name: 'long_name4',
          short_name: 'short_name0',
          types: [
            'types7',
            'types8'
          ],
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        AddressComponent.new(
          long_name: 'long_name4',
          short_name: 'short_name0',
          types: [
            'types7',
            'types8'
          ],
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        )
      ],
      adr_address: '<span class="street-address">48 Pirrama Rd</span>, <span class="locality">Pyrmont</span> <span class="region">NSW</span> <span class="postal-code">2009</span>, <span class="country-name">Australia</span>',
      business_status: BusinessStatus::OPERATIONAL,
      curbside_pickup: false,
      current_opening_hours: CurrentOpeningHours.new(
        open_now: false,
        periods: [
          PlaceOpeningHoursPeriod.new(
            open: PlaceOpeningHoursPeriodDetail.new(
              day: 0.52,
              time: 'time4',
              date: 'date8',
              truncated: false,
              additional_properties: {
                'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
              }
            ),
            close: PlaceOpeningHoursPeriodDetail.new(
              day: 26.5,
              time: 'time8',
              date: 'date4',
              truncated: false,
              additional_properties: {
                'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
              }
            ),
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          )
        ],
        special_days: [
          PlaceSpecialDay.new(
            date: 'date4',
            exceptional_hours: false,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          PlaceSpecialDay.new(
            date: 'date4',
            exceptional_hours: false,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          )
        ],
        type: 'type0',
        weekday_text: [
          'weekday_text5',
          'weekday_text6',
          'weekday_text7'
        ],
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      formatted_address: '48 Pirrama Rd, Pyrmont NSW 2009, Australia',
      formatted_phone_number: '(02) 9374 4000',
      icon: 'https://maps.gstatic.com/mapfiles/place_api/icons/v1/png_71/generic_business-71.png',
      international_phone_number: '+61 2 9374 4000',
      name: 'Google Workplace 6',
      place_id: 'ChIJN1t_tDeuEmsRUsoyG83frY4',
      rating: 4.1,
      types: [
        'point_of_interest',
        'establishment'
      ],
      url: 'https://maps.google.com/?cid=10281119596374313554',
      user_ratings_total: 931,
      utc_offset: 600,
      vicinity: '48 Pirrama Road, Pyrmont',
      website: 'http://google.com',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  status: PlacesSearchStatus::REQUEST_DENIED,
  error_message: 'Error while parsing \'fields\' parameter: Unsupported field name \'invalid\'. ',
  info_messages: [
    'info_messages0',
    'info_messages1'
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

