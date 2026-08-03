
# Language 1

The language in which to return results.

* See the [list of supported languages](https://developers.google.com/maps/faq#languagesupport). Google often updates the supported languages, so this list may not be exhaustive.
* If `language` is not supplied, the API attempts to use the preferred language as specified in the `Accept-Language` header.
* The API does its best to provide a street address that is readable for both the user and locals. To achieve that goal, it returns street addresses in the local language, transliterated to a script readable by the user if necessary, observing the preferred language. All other addresses are returned in the preferred language. Address components are all returned in the same language, which is chosen from the first component.
* If a name is not available in the preferred language, the API uses the closest match.
* The preferred language has a small influence on the set of results that the API chooses to return, and the order in which they are returned. The geocoder interprets abbreviations differently depending on language, such as the abbreviations for street types, or synonyms that may be valid in one language but not in another. For example, _utca_ and _tér_ are synonyms for street in Hungarian.

## Enumeration

`Language1`

## Fields

| Name |
|  --- |
| `AR` |
| `BG` |
| `BN` |
| `CA` |
| `CS` |
| `DA` |
| `DE` |
| `EL` |
| `EN` |
| `ENAU` |
| `ENGB` |
| `ES` |
| `EU` |
| `FA` |
| `FI` |
| `FIL` |
| `FR` |
| `GL` |
| `GU` |
| `HI` |
| `HR` |
| `HU` |
| `ID` |
| `IT` |
| `IW` |
| `JA` |
| `KN` |
| `KO` |
| `LT` |
| `LV` |
| `ML` |
| `MR` |
| `NL` |
| `NO` |
| `PL` |
| `PT` |
| `PTBR` |
| `PTPT` |
| `RO` |
| `RU` |
| `SK` |
| `SL` |
| `SR` |
| `SV` |
| `TA` |
| `TE` |
| `TH` |
| `TL` |
| `TR` |
| `UK` |
| `VI` |
| `ZHCN` |
| `ZHTW` |

## Example

```ruby
language1 = Language1::DE
```

