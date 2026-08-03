
# Place Editorial Summary

Contains a summary of the place. A summary is comprised of a textual overview, and also includes the language code for these if applicable. Summary text must be presented as-is and can not be modified or altered.

*This model accepts additional fields of type Object.*

## Structure

`PlaceEditorialSummary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `overview` | `String` | Optional | A medium-length textual summary of the place. |
| `language` | `String` | Optional | The language of the previous fields. May not always be present. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
place_editorial_summary = PlaceEditorialSummary.new(
  overview: 'overview8',
  language: 'language8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

