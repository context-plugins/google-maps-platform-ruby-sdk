
# Distance Matrix Response

*This model accepts additional fields of type Object.*

## Structure

`DistanceMatrixResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `origin_addresses` | `Array[String]` | Required | An array of addresses as returned by the API from your original request. These are formatted by the geocoder and localized according to the language parameter passed with the request. This content is meant to be read as-is. Do not programatically parse the formatted addresses. |
| `destination_addresses` | `Array[String]` | Required | An array of addresses as returned by the API from your original request. As with `origin_addresses`, these are localized if appropriate. This content is meant to be read as-is. Do not programatically parse the formatted addresses. |
| `rows` | [`Array[DistanceMatrixRow]`](../../doc/models/distance-matrix-row.md) | Required | An array of elements, which in turn each contain a `status`, `duration`, and `distance` element. |
| `status` | [`DistanceMatrixStatus`](../../doc/models/distance-matrix-status.md) | Required | - |
| `error_message` | `String` | Optional | A string containing the human-readable text of any errors encountered while the request was being processed. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
distance_matrix_response = DistanceMatrixResponse.new(
  origin_addresses: [
    'origin_addresses5',
    'origin_addresses6',
    'origin_addresses7'
  ],
  destination_addresses: [
    'destination_addresses8'
  ],
  rows: [
    DistanceMatrixRow.new(
      elements: [
        DistanceMatrixElement.new(
          status: DistanceMatrixElementStatus::OK,
          fare: Fare1.new(
            currency: 'currency0',
            value: 12.62,
            text: 'text0',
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
          duration_in_traffic: DurationInTraffic.new(
            text: 'text6',
            value: 178.58,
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
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        )
      ],
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  status: DistanceMatrixStatus::OK,
  error_message: 'You have exceeded your rate-limit for this API.',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

