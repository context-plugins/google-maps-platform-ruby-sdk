
# Time Zone Text Value Object

An object containing Unix time, a time zone, and its formatted text representation.

*This model accepts additional fields of type Object.*

## Structure

`TimeZoneTextValueObject`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `text` | `String` | Required | The time specified as a string in the time zone. |
| `value` | `Float` | Required | The time specified as Unix time, or seconds since midnight, January 1, 1970 UTC. |
| `time_zone` | `String` | Required | Contains the time zone. The value is the name of the time zone as defined in the [IANA Time Zone Database](http://www.iana.org/time-zones), e.g. "America/New_York". |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
time_zone_text_value_object = TimeZoneTextValueObject.new(
  text: 'text2',
  value: 156.5,
  time_zone: 'time_zone0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

