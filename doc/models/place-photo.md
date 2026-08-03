
# Place Photo

A photo of a Place. The photo can be accesed via the [Place Photo](https://developers.google.com/places/web-service/photos) API using an url in the following pattern:

```
https://maps.googleapis.com/maps/api/place/photo?maxwidth=400&photo_reference=photo_reference&key=YOUR_API_KEY
```

See [Place Photos](https://developers.google.com/places/web-service/photos) for more information.

*This model accepts additional fields of type Object.*

## Structure

`PlacePhoto`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `height` | `Float` | Required | The height of the photo. |
| `width` | `Float` | Required | The width of the photo. |
| `html_attributions` | `Array[String]` | Required | The HTML attributions for the photo. |
| `photo_reference` | `String` | Required | A string used to identify the photo when you perform a Photo request. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
place_photo = PlacePhoto.new(
  height: 212.98,
  width: 221.14,
  html_attributions: [
    'html_attributions9',
    'html_attributions0',
    'html_attributions1'
  ],
  photo_reference: 'Aap_uEDY1GahdnFHaMArH3g6W4bELCIn9yaZ0XGqh1-G2lX3OwzTExM6g-_0U8qedk5o3R1SmtMK-NMt34dDMcCNnc4DWREX0vQEH9DjvfF70ZPHo3IFbT-TU_oCNCCB3kxe36EsdXeoKEtRH74NueUIeslebZuVeteDpKvpwVqxRpZFVSjS',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

