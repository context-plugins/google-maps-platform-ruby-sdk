
# Directions Transit Agency

*This model accepts additional fields of type Object.*

## Structure

`DirectionsTransitAgency`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | The name of this transit agency. |
| `phone` | `String` | Optional | The transit agency's phone number. |
| `url` | `String` | Optional | The transit agency's URL. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
directions_transit_agency = DirectionsTransitAgency.new(
  name: 'name8',
  phone: 'phone2',
  url: 'url2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

