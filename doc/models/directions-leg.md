
# Directions Leg

*This model accepts additional fields of type Object.*

## Structure

`DirectionsLeg`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `arrival_time` | [`ArrivalTime`](../../doc/models/arrival-time.md) | Optional | - |
| `departure_time` | [`DepartureTime`](../../doc/models/departure-time.md) | Optional | - |
| `distance` | [`Distance`](../../doc/models/distance.md) | Optional | - |
| `duration` | [`Duration`](../../doc/models/duration.md) | Optional | - |
| `duration_in_traffic` | [`DurationInTraffic`](../../doc/models/duration-in-traffic.md) | Optional | - |
| `end_address` | `String` | Required | Contains the human-readable address (typically a street address) from reverse geocoding the `end_location` of this leg. This content is meant to be read as-is. Do not programmatically parse the formatted address. |
| `end_location` | [`EndLocation`](../../doc/models/end-location.md) | Required | - |
| `start_address` | `String` | Required | Contains the human-readable address (typically a street address) resulting from reverse geocoding the `start_location` of this leg. This content is meant to be read as-is. Do not programmatically parse the formatted address. |
| `start_location` | [`StartLocation`](../../doc/models/start-location.md) | Required | - |
| `steps` | [`Array[DirectionsStep]`](../../doc/models/directions-step.md) | Required | An array of steps denoting information about each separate step of the leg of the journey. |
| `traffic_speed_entry` | [`Array[DirectionsTrafficSpeedEntry]`](../../doc/models/directions-traffic-speed-entry.md) | Required | Information about traffic speed along the leg. |
| `via_waypoint` | [`Array[DirectionsViaWaypoint]`](../../doc/models/directions-via-waypoint.md) | Required | The locations of via waypoints along this leg. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
directions_leg = DirectionsLeg.new(
  end_address: 'end_address0',
  end_location: EndLocation.new(
    lat: 207.76,
    lng: 215.7,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  start_address: 'start_address2',
  start_location: StartLocation.new(
    lat: 108.44,
    lng: 59.02,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  steps: [
    DirectionsStep.new(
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
      html_instructions: 'html_instructions6',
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
      travel_mode: TravelMode::TRANSIT,
      distance: Distance.new(
        text: 'text0',
        value: 142.22,
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      maneuver: Maneuver::TURNSLIGHTLEFT,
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
  ],
  traffic_speed_entry: [
    DirectionsTrafficSpeedEntry.new(
      speed_category: 'speed_category6',
      offset_meters: 59.06,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  via_waypoint: [
    DirectionsViaWaypoint.new(
      location: Location.new(
        lat: 205.22,
        lng: 218.24,
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      step_index: 140,
      step_interpolation: 36.54,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  arrival_time: ArrivalTime.new(
    text: 'text4',
    value: 165.86,
    time_zone: 'time_zone6',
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
  distance: Distance.new(
    text: 'text0',
    value: 142.22,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  duration: Duration.new(
    text: 'text6',
    value: 224.48,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  duration_in_traffic: DurationInTraffic.new(
    text: 'text6',
    value: 178.58,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

