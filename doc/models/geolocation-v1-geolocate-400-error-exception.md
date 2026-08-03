
# Geolocation V1 Geolocate 400 Error Exception

*This model accepts additional fields of type Object.*

## Structure

`GeolocationV1Geolocate400ErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `error` | [`ErrorObject`](../../doc/models/error-object.md) | Required | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue GeolocationV1Geolocate400ErrorException => e
  puts "Caught GeolocationV1Geolocate400ErrorException: #{e.message}"
end
```

