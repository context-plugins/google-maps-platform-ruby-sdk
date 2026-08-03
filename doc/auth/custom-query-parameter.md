
# Custom Query Parameter



Documentation for accessing and setting credentials for ApiKeyAuth.

## Auth Credentials

| Name | Type | Description | Getter |
|  --- | --- | --- | --- |
| key | `String` | - | `key` |



**Note:** Auth credentials can be set using named parameter for any of the above credentials (e.g. `key`) in the client initialization.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```ruby
require 'google_maps_platform'
include GoogleMapsPlatform

client = Client.new(
  custom_query_authentication_credentials: CustomQueryAuthenticationCredentials.new(
    key: 'key'
  )
)
```


