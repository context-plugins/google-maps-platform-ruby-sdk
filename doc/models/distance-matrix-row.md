
# Distance Matrix Row

*This model accepts additional fields of type Object.*

## Structure

`DistanceMatrixRow`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `elements` | [`Array[DistanceMatrixElement]`](../../doc/models/distance-matrix-element.md) | Required | When the Distance Matrix API returns results, it places them within a JSON rows array. Even if no results are returned (such as when the origins and/or destinations don't exist), it still returns an empty array.<br><br>Rows are ordered according to the values in the origin parameter of the request. Each row corresponds to an origin, and each element within that row corresponds to a pairing of the origin with a destination value.<br><br>Each row array contains one or more element entries, which in turn contain the information about a single origin-destination pairing. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
distance_matrix_row = DistanceMatrixRow.new(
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
```

