
# Place Opening Hours Period

*This model accepts additional fields of type Object.*

## Structure

`PlaceOpeningHoursPeriod`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `open` | [`PlaceOpeningHoursPeriodDetail`](../../doc/models/place-opening-hours-period-detail.md) | Required | - |
| `close` | [`PlaceOpeningHoursPeriodDetail`](../../doc/models/place-opening-hours-period-detail.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
place_opening_hours_period = PlaceOpeningHoursPeriod.new(
  open: PlaceOpeningHoursPeriodDetail.new(
    day: 0.52,
    time: '1700',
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
```

