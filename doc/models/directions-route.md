
# Directions Route

Routes consist of nested `legs` and `steps`.

*This model accepts additional fields of type Object.*

## Structure

`DirectionsRoute`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `legs` | [`Array[DirectionsLeg]`](../../doc/models/directions-leg.md) | Required | An array which contains information about a leg of the route, between two locations within the given route. A separate leg will be present for each waypoint or destination specified. (A route with no waypoints will contain exactly one leg within the legs array.) Each leg consists of a series of steps. |
| `bounds` | [`Bounds1`](../../doc/models/bounds-1.md) | Required | - |
| `copyrights` | `String` | Required | Contains the copyright notices to be displayed for this route. You must handle and display this information yourself. This content is meant to be read as-is. Do not programmatically parse this display-only content. |
| `summary` | `String` | Required | Contains a short textual description for the route, suitable for naming and disambiguating the route from alternatives. |
| `waypoint_order` | `Array[Integer]` | Required | An array indicating the order of any waypoints in the calculated route. This waypoints may be reordered if the request was passed optimize:true within its waypoints parameter. |
| `warnings` | `Array[String]` | Required | Contains an array of warnings to be displayed when showing these directions. You must handle and display these warnings yourself. |
| `overview_polyline` | [`OverviewPolyline`](../../doc/models/overview-polyline.md) | Required | - |
| `fare` | [`Fare1`](../../doc/models/fare-1.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
directions_route = DirectionsRoute.new(
  legs: [
    DirectionsLeg.new(
      end_address: 'end_address8',
      end_location: EndLocation.new(
        lat: 207.76,
        lng: 215.7,
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      start_address: 'start_address0',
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
  ],
  bounds: Bounds1.new(
    northeast: Northeast.new(
      lat: 194.96,
      lng: 27.5,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    southwest: Southwest.new(
      lat: 1.22,
      lng: 166.24,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  copyrights: 'copyrights6',
  summary: 'summary0',
  waypoint_order: [
    1,
    2,
    3
  ],
  warnings: [
    'warnings4',
    'warnings5',
    'warnings6'
  ],
  overview_polyline: OverviewPolyline.new(
    points: 'chnwEbderQ?XR@D?@?',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  fare: Fare1.new(
    currency: 'currency0',
    value: 12.62,
    text: 'text0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

