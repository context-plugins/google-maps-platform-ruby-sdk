
# Opening Hours

*This model accepts additional fields of type Object.*

## Structure

`OpeningHours`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `open_now` | `TrueClass \| FalseClass` | Optional | A boolean value indicating if the place is open at the current time. |
| `periods` | [`Array[PlaceOpeningHoursPeriod]`](../../doc/models/place-opening-hours-period.md) | Optional | An array of opening periods covering seven days, starting from Sunday, in chronological order. |
| `special_days` | [`Array[PlaceSpecialDay]`](../../doc/models/place-special-day.md) | Optional | An array of up to seven entries corresponding to the next seven days. |
| `type` | `String` | Optional | A type string used to identify the type of secondary hours (for example, `DRIVE_THROUGH`, `HAPPY_HOUR`, `DELIVERY`, `TAKEOUT`, `KITCHEN`, `BREAKFAST`, `LUNCH`, `DINNER`, `BRUNCH`, `PICKUP`, `SENIOR_HOURS`). Set for `secondary_opening_hours` only. |
| `weekday_text` | `Array[String]` | Optional | An array of strings describing in human-readable text the hours of the place. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
opening_hours = OpeningHours.new(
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
    ),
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
    ),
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
    )
  ],
  type: 'type8',
  weekday_text: [
    'Monday: 9:00 AM – 5:00 PM',
    'Tuesday: 9:00 AM – 5:00 PM',
    'Wednesday: 9:00 AM – 5:00 PM',
    'Thursday: 9:00 AM – 5:00 PM',
    'Friday: 9:00 AM – 5:00 PM',
    'Saturday: Closed',
    'Sunday: Closed'
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

