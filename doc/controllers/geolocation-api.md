# Geolocation API

```ruby
geolocation_api = client.geolocation_api
```

## Class Name

`GeolocationApi`


# Geolocate

Geolocation API returns a location and accuracy radius based on information about cell towers and WiFi nodes that the mobile client can detect. This document describes the protocol used to send this data to the server and to return a response to the client.

Communication is done over HTTPS using POST. Both request and response are formatted as JSON, and the content type of both is `application/json`.

You must specify a key in your request, included as the value of a`key` parameter. A `key` is your application's  API key. This key identifies your application for purposes of quota management. Learn how to [get a key](https://developers.google.com/maps/documentation/geolocation/get-api-key).

```ruby
def geolocate(body: nil)
```

## Authentication

This endpoint requires [ApiKeyAuth](../../doc/auth/custom-query-parameter.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`GeolocationV1GeolocateRequest`](../../doc/models/geolocation-v1-geolocate-request.md) | Body, Optional | The request body must be formatted as JSON. |

## Response Type

**200**: 200 OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`GeolocationV1GeolocateResponse`](../../doc/models/geolocation-v1-geolocate-response.md).

## Example Usage

```ruby
body = GeolocationV1GeolocateRequest.new(
  consider_ip: 'false',
  wifi_access_points: [
    WiFiAccessPoint.new(
      mac_address: '84:d4:7e:09:a5:f1',
      signal_strength: -43,
      signal_to_noise_ratio: 0
    ),
    WiFiAccessPoint.new(
      mac_address: '44:48:c1:a6:f3:d0',
      signal_strength: -55,
      signal_to_noise_ratio: 0
    )
  ]
)

result = geolocation_api.geolocate(body: body)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Example Response *(as JSON)*

```json
{
  "location": {
    "lat": 37.421925,
    "lng": -122.0841293
  },
  "accuracy": 30
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 BAD REQUEST | [`GeolocationV1Geolocate400ErrorException`](../../doc/models/geolocation-v1-geolocate-400-error-exception.md) |
| 404 | 404 NOT FOUND | [`GeolocationV1Geolocate404ErrorException`](../../doc/models/geolocation-v1-geolocate-404-error-exception.md) |

