
# Directions Response

*This model accepts additional fields of type Object.*

## Structure

`DirectionsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `geocoded_waypoints` | [`Array[DirectionsGeocodedWaypoint]`](../../doc/models/directions-geocoded-waypoint.md) | Optional | Contains an array with details about the geocoding of origin, destination and waypoints. Elements in the geocoded_waypoints array correspond, by their zero-based position, to the origin, the waypoints in the order they are specified, and the destination.<br><br>These details will not be present for waypoints specified as textual latitude/longitude values if the service returns no results. This is because such waypoints are only reverse geocoded to obtain their representative address after a route has been found. An empty JSON object will occupy the corresponding places in the geocoded_waypoints array. |
| `routes` | [`Array[DirectionsRoute]`](../../doc/models/directions-route.md) | Required | Contains an array of routes from the origin to the destination. Routes consist of nested Legs and Steps. |
| `status` | [`DirectionsStatus`](../../doc/models/directions-status.md) | Required | - |
| `available_travel_modes` | [`Array[TravelMode]`](../../doc/models/travel-mode.md) | Optional | Contains an array of available travel modes. This field is returned when a request specifies a travel mode and gets no results. The array contains the available travel modes in the countries of the given set of waypoints. This field is not returned if one or more of the waypoints are 'via waypoints'. |
| `error_message` | `String` | Optional | When the service returns a status code other than `OK`, there may be an additional `error_message` field within the response object. This field contains more detailed information about the reasons behind the given status code. This field is not always returned, and its content is subject to change. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
directions_response = DirectionsResponse.new(
  routes: [
    DirectionsRoute.new(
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
      copyrights: 'copyrights4',
      summary: 'summary8',
      waypoint_order: [
        97
      ],
      warnings: [
        'warnings2'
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
  ],
  status: DirectionsStatus::OVER_DAILY_LIMIT,
  geocoded_waypoints: [
    DirectionsGeocodedWaypoint.new(
      geocoder_status: GeocoderStatus::OK,
      partial_match: JSON.parse('{"key1":"val1","key2":"val2"}'),
      place_id: 'place_id4',
      area_type: [
        AreaType::AMUSEMENT_PARK
      ],
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  available_travel_modes: [
    TravelMode::WALKING
  ],
  error_message: 'error_message6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

