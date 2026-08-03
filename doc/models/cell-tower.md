
# Cell Tower

Attributes used to describe a cell tower. The following optional fields are not currently used, but may be included if values are available: `age`, `signalStrength`, `timingAdvance`.

*This model accepts additional fields of type Object.*

## Structure

`CellTower`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cell_id` | `Integer` | Required | Unique identifier of the cell. On GSM, this is the Cell ID (CID); CDMA networks use the Base Station ID (BID). WCDMA networks use the UTRAN/GERAN Cell Identity (UC-Id), which is a 32-bit value concatenating the Radio Network Controller (RNC) and Cell ID. Specifying only the 16-bit Cell ID value in WCDMA networks may return inaccurate results. |
| `location_area_code` | `Integer` | Required | The Location Area Code (LAC) for GSM and WCDMA networks. The Network ID (NID) for CDMA networks. |
| `mobile_country_code` | `Integer` | Required | The cell tower's Mobile Country Code (MCC). |
| `mobile_network_code` | `Integer` | Required | The cell tower's Mobile Network Code. This is the MNC for GSM and WCDMA; CDMA uses the System ID (SID). |
| `age` | `Integer` | Optional | The number of milliseconds since this cell was primary. If age is 0, the cellId represents a current measurement. |
| `signal_strength` | `Float` | Optional | Radio signal strength measured in dBm. |
| `timing_advance` | `Float` | Optional | The timing advance value. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
cell_tower = CellTower.new(
  cell_id: 142,
  location_area_code: 236,
  mobile_country_code: 210,
  mobile_network_code: 216,
  age: 96,
  signal_strength: 120.64,
  timing_advance: 139.62,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

