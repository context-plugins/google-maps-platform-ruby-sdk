
# V1 Nearest Roads 400 Error Exception

*This model accepts additional fields of type Object.*

## Structure

`V1NearestRoads400ErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `error` | [`NearestRoadsError`](../../doc/models/nearest-roads-error.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue V1NearestRoads400ErrorException => e
  puts "Caught V1NearestRoads400ErrorException: #{e.message}"
end
```

