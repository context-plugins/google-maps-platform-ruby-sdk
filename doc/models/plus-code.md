
# Plus Code

An encoded location reference, derived from latitude and longitude coordinates, that represents an area, 1/8000th of a degree by 1/8000th of a degree (about 14m x 14m at the equator) or smaller. Plus codes can be used as a replacement for street addresses in places where they do not exist (where buildings are not numbered or streets are not named).

Site describing Plus Codes.: [https://plus.codes/](https://plus.codes/)

*This model accepts additional fields of type Object.*

## Structure

`PlusCode`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `compound_code` | `String` | Optional | The `compound_code` is a 6 character or longer local code with an explicit location (`CWC8+R9, Mountain View, CA, USA`). Some APIs may return an empty string if the `compound_code` is not available. |
| `global_code` | `String` | Required | The `global_code` is a 4 character area code and 6 character or longer local code (`849VCWC8+R9`). |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
plus_code = PlusCode.new(
  global_code: 'global_code4',
  compound_code: 'compound_code2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

