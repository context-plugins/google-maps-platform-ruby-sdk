
# Geolocation Request

The request body must be formatted as JSON. The following fields are supported, and all fields are optional.

*This model accepts additional fields of type Object.*

## Structure

`GeolocationRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `home_mobile_country_code` | `Integer` | Optional | The cell tower's Mobile Country Code (MCC). |
| `home_mobile_network_code` | `Integer` | Optional | The cell tower's Mobile Network Code. This is the MNC for GSM and WCDMA; CDMA uses the System ID (SID). |
| `radio_type` | `String` | Optional | The mobile radio type. Supported values are lte, gsm, cdma, and wcdma. While this field is optional, it should be included if a value is available, for more accurate results. |
| `carrier` | `String` | Optional | The carrier name. |
| `consider_ip` | `String` | Optional | Specifies whether to fall back to IP geolocation if wifi and cell tower signals are not available. Defaults to true. Set considerIp to false to disable fall back. |
| `cell_towers` | [`Array[CellTower]`](../../doc/models/cell-tower.md) | Optional | The request body's cellTowers array contains zero or more cell tower objects. |
| `wifi_access_points` | [`Array[WiFiAccessPoint]`](../../doc/models/wi-fi-access-point.md) | Optional | An array of two or more WiFi access point objects. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
geolocation_request = GeolocationRequest.new(
  home_mobile_country_code: 28,
  home_mobile_network_code: 248,
  radio_type: 'radioType0',
  carrier: 'carrier0',
  consider_ip: 'considerIp2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

