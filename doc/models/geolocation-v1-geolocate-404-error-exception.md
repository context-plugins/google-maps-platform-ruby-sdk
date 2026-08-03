
# Geolocation V1 Geolocate 404 Error Exception

*This model accepts additional fields of type Object.*

## Structure

`GeolocationV1Geolocate404ErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `error` | [`ErrorObject`](../../doc/models/error-object.md) | Required | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue GeolocationV1Geolocate404ErrorException => e
  puts "Caught GeolocationV1Geolocate404ErrorException: #{e.message}"
end
```

