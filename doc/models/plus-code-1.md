
# Plus Code 1

*This model accepts additional fields of type Object.*

## Structure

`PlusCode1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `compound_code` | `String` | Optional | The `compound_code` is a 6 character or longer local code with an explicit location (`CWC8+R9, Mountain View, CA, USA`). Some APIs may return an empty string if the `compound_code` is not available. |
| `global_code` | `String` | Required | The `global_code` is a 4 character area code and 6 character or longer local code (`849VCWC8+R9`). |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
plus_code1 = PlusCode1.new(
  global_code: 'global_code8',
  compound_code: 'compound_code8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

