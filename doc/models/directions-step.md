
# Directions Step

Each element in the steps array defines a single step of the calculated directions. A step is the most atomic unit of a direction's route, containing a single step describing a specific, single instruction on the journey. E.g. "Turn left at W. 4th St." The step not only describes the instruction but also contains distance and duration information relating to how this step relates to the following step. For example, a step denoted as "Merge onto I-80 West" may contain a duration of "37 miles" and "40 minutes," indicating that the next step is 37 miles/40 minutes from this step.

When using the Directions API to search for transit directions, the steps array will include additional transit details in the form of a transit_details array. If the directions include multiple modes of transportation, detailed directions will be provided for walking or driving steps in an inner steps array. For example, a walking step will include directions from the start and end locations: "Walk to Innes Ave & Fitch St". That step will include detailed walking directions for that route in the inner steps array, such as: "Head north-west", "Turn left onto Arelious Walker", and "Turn left onto Innes Ave".

*This model accepts additional fields of type Object.*

## Structure

`DirectionsStep`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `distance` | [`Distance`](../../doc/models/distance.md) | Optional | - |
| `duration` | [`Duration`](../../doc/models/duration.md) | Required | - |
| `end_location` | [`EndLocation`](../../doc/models/end-location.md) | Required | - |
| `html_instructions` | `String` | Required | Contains formatted instructions for this step, presented as an HTML text string. This content is meant to be read as-is. Do not programmatically parse this display-only content. |
| `maneuver` | [`Maneuver`](../../doc/models/maneuver.md) | Optional | - |
| `polyline` | [`Polyline`](../../doc/models/polyline.md) | Required | - |
| `start_location` | [`StartLocation`](../../doc/models/start-location.md) | Required | - |
| `transit_details` | [`TransitDetails`](../../doc/models/transit-details.md) | Optional | - |
| `travel_mode` | [`TravelMode`](../../doc/models/travel-mode.md) | Required | - |
| `steps` | `Object` | Optional | Contains detailed directions for walking or driving steps in transit directions. Substeps are only available when travel_mode is set to "transit". The inner steps array is of the same type as steps. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
directions_step = DirectionsStep.new(
  duration: Duration.new(
    text: 'text6',
    value: 224.48,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  end_location: EndLocation.new(
    lat: 207.76,
    lng: 215.7,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  html_instructions: 'html_instructions4',
  polyline: Polyline.new(
    points: 'chnwEbderQ?XR@D?@?',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  start_location: StartLocation.new(
    lat: 108.44,
    lng: 59.02,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  travel_mode: TravelMode::DRIVING,
  distance: Distance.new(
    text: 'text0',
    value: 142.22,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  maneuver: Maneuver::TURNLEFT,
  transit_details: TransitDetails.new(
    arrival_stop: DirectionsTransitStop.new(
      location: Location.new(
        lat: 205.22,
        lng: 218.24,
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      name: 'name8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    arrival_time: ArrivalTime.new(
      text: 'text4',
      value: 165.86,
      time_zone: 'time_zone6',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    departure_stop: DirectionsTransitStop.new(
      location: Location.new(
        lat: 205.22,
        lng: 218.24,
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      name: 'name4',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    departure_time: DepartureTime.new(
      text: 'text0',
      value: 77.12,
      time_zone: 'time_zone2',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    headsign: 'headsign6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  steps: JSON.parse('{"key1":"val1","key2":"val2"}'),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

