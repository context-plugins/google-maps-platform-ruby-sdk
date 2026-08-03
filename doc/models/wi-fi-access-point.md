
# Wi Fi Access Point

Attributes used to describe a WiFi access point.

*This model accepts additional fields of type Object.*

## Structure

`WiFiAccessPoint`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mac_address` | `String` | Required | The MAC address of the WiFi node. It's typically called a BSS, BSSID or MAC address. Separators must be `:` (colon). |
| `signal_strength` | `Integer` | Optional | The current signal strength measured in dBm. |
| `signal_to_noise_ratio` | `Integer` | Optional | The current signal to noise ratio measured in dB. |
| `age` | `Integer` | Optional | The number of milliseconds since this access point was detected. |
| `channel` | `Integer` | Optional | The channel over which the client is communication with the access point. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
wi_fi_access_point = WiFiAccessPoint.new(
  mac_address: 'macAddress0',
  signal_strength: 40,
  signal_to_noise_ratio: 166,
  age: 104,
  channel: 10,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

