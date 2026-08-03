
# Time Zone Response

*This model accepts additional fields of type Object.*

## Structure

`TimeZoneResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `dst_offset` | `Float` | Optional | The offset for daylight-savings time in seconds. This will be zero if the time zone is not in Daylight Savings Time during the specified `timestamp`. |
| `raw_offset` | `Float` | Optional | The offset from UTC (in seconds) for the given location. This does not take into effect daylight savings. |
| `time_zone_id` | `String` | Optional | a string containing the ID of the time zone, such as "America/Los_Angeles" or "Australia/Sydney". These IDs are defined by [Unicode Common Locale Data Repository (CLDR) project](http://cldr.unicode.org/), and currently available in file timezone.xml. When a timezone has several IDs, the canonical one is returned. In xml responses, this is the first alias of each timezone. For example, "Asia/Calcutta" is returned, not "Asia/Kolkata". |
| `time_zone_name` | `String` | Optional | The long form name of the time zone. This field will be localized if the language parameter is set. eg. `Pacific Daylight Time` or `Australian Eastern Daylight Time`. |
| `status` | [`TimeZoneStatus`](../../doc/models/time-zone-status.md) | Required | - |
| `error_message` | `String` | Optional | Detailed information about the reasons behind the given status code. Included if status other than `Ok`. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
time_zone_response = TimeZoneResponse.new(
  status: TimeZoneStatus::UNKNOWN_ERROR,
  dst_offset: 65.84,
  raw_offset: 150.96,
  time_zone_id: 'timeZoneId8',
  time_zone_name: 'timeZoneName0',
  error_message: 'errorMessage0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

