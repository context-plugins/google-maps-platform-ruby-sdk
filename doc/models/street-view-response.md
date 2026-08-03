
# Street View Response

*This model accepts additional fields of type Object.*

## Structure

`StreetViewResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `copyright` | `String` | Optional | Contains the copyright notices associated with this panorama. |
| `date` | `String` | Optional | A string indicating year and month that the panorama was captured. |
| `location` | [`Location`](../../doc/models/location.md) | Optional | - |
| `pano_id` | `String` | Optional | A specific panorama ID. These are generally stable, though panoramas may change ID over time as imagery is refreshed. |
| `status` | [`StreetViewStatus`](../../doc/models/street-view-status.md) | Required | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
street_view_response = StreetViewResponse.new(
  status: StreetViewStatus::ZERO_RESULTS,
  copyright: 'copyright0',
  date: 'date2',
  location: Location.new(
    lat: 205.22,
    lng: 218.24,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  pano_id: 'tu510ie_z4ptBZYo2BGEJg',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

