
# Editorial Summary

*This model accepts additional fields of type Object.*

## Structure

`EditorialSummary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `overview` | `String` | Optional | A medium-length textual summary of the place. |
| `language` | `String` | Optional | The language of the previous fields. May not always be present. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
editorial_summary = EditorialSummary.new(
  overview: 'overview2',
  language: 'language2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

