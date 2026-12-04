# DocSpring::JobSourceInput

## Class instance methods

### `openapi_one_of`

Returns the list of classes defined in oneOf.

#### Example

```ruby
require 'docspring'

DocSpring::JobSourceInput.openapi_one_of
# =>
# [
#   :'Base64JobSource',
#   :'CombinedPdfJobSource',
#   :'CustomFileJobSource',
#   :'JobFileJobSource',
#   :'SubmissionJobSource',
#   :'UploadJobSource',
#   :'UrlJobSource'
# ]
```

### `openapi_discriminator_name`

Returns the discriminator's property name.

#### Example

```ruby
require 'docspring'

DocSpring::JobSourceInput.openapi_discriminator_name
# => :'type'
```

### `openapi_discriminator_name`

Returns the discriminator's mapping.

#### Example

```ruby
require 'docspring'

DocSpring::JobSourceInput.openapi_discriminator_mapping
# =>
# {
#   :'base64' => :'Base64JobSource',
#   :'combined_pdf' => :'CombinedPdfJobSource',
#   :'custom_file' => :'CustomFileJobSource',
#   :'job' => :'JobFileJobSource',
#   :'submission' => :'SubmissionJobSource',
#   :'upload' => :'UploadJobSource',
#   :'url' => :'UrlJobSource'
# }
```

### build

Find the appropriate object from the `openapi_one_of` list and casts the data into it.

#### Example

```ruby
require 'docspring'

DocSpring::JobSourceInput.build(data)
# => #<Base64JobSource:0x00007fdd4aab02a0>

DocSpring::JobSourceInput.build(data_that_doesnt_match)
# => nil
```

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| **data** | **Mixed** | data to be matched against the list of oneOf items |

#### Return type

- `Base64JobSource`
- `CombinedPdfJobSource`
- `CustomFileJobSource`
- `JobFileJobSource`
- `SubmissionJobSource`
- `UploadJobSource`
- `UrlJobSource`
- `nil` (if no type matches)

