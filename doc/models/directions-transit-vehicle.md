
# Directions Transit Vehicle

*This model accepts additional fields of type Object.*

## Structure

`DirectionsTransitVehicle`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `icon` | `String` | Optional | Contains the URL for an icon associated with this vehicle type. |
| `local_icon` | `String` | Optional | Contains the URL for the icon associated with this vehicle type, based on the local transport signage. |
| `name` | `String` | Required | The name of this vehicle, capitalized. |
| `vehicle_type` | [`VehicleType`](../../doc/models/vehicle-type.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
directions_transit_vehicle = DirectionsTransitVehicle.new(
  name: 'Train',
  icon: 'icon0',
  local_icon: 'local_icon6',
  vehicle_type: VehicleType::SHARE_TAXI,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

