
# Distance Matrix Element

*This model accepts additional fields of type Object.*

## Structure

`DistanceMatrixElement`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fare` | [`Fare1`](../../doc/models/fare-1.md) | Optional | - |
| `distance` | [`Distance`](../../doc/models/distance.md) | Optional | - |
| `duration_in_traffic` | [`DurationInTraffic`](../../doc/models/duration-in-traffic.md) | Optional | - |
| `duration` | [`Duration`](../../doc/models/duration.md) | Optional | - |
| `status` | [`DistanceMatrixElementStatus`](../../doc/models/distance-matrix-element-status.md) | Required | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
distance_matrix_element = DistanceMatrixElement.new(
  status: DistanceMatrixElementStatus::ZERO_RESULTS,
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
```

