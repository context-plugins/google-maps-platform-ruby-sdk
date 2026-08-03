
# Directions Transit Line

*This model accepts additional fields of type Object.*

## Structure

`DirectionsTransitLine`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `agencies` | [`Array[DirectionsTransitAgency]`](../../doc/models/directions-transit-agency.md) | Required | The transit agency (or agencies) that operates this transit line. |
| `color` | `String` | Optional | The color commonly used in signage for this line. |
| `name` | `String` | Required | The full name of this transit line, e.g. "8 Avenue Local". |
| `short_name` | `String` | Optional | The short name of this transit line. This will normally be a line number, such as "M7" or "355". |
| `text_color` | `String` | Optional | The color commonly used in signage for this line. |
| `url` | `String` | Optional | Contains the URL for this transit line as provided by the transit agency. |
| `icon` | `String` | Optional | Contains the URL for the icon associated with this line. |
| `vehicle` | [`DirectionsTransitVehicle`](../../doc/models/directions-transit-vehicle.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
directions_transit_line = DirectionsTransitLine.new(
  agencies: [
    DirectionsTransitAgency.new(
      name: 'name8',
      phone: 'phone2',
      url: 'url2',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  name: 'name2',
  color: '#ce8e00',
  short_name: 'short_name6',
  text_color: '#121212',
  url: 'url6',
  icon: 'icon4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

