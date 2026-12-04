# DocSpring::PdfPermissionsInput

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **print** | **Boolean** | Print the PDF. | [optional] |
| **copy** | **Boolean** | Copy its text and images. | [optional] |
| **modify** | **Boolean** | Change it, fill its forms and assemble its pages. | [optional] |
| **annotate** | **Boolean** | Add comments and annotations. | [optional] |

## Example

```ruby
require 'docspring'

instance = DocSpring::PdfPermissionsInput.new(
  print: null,
  copy: null,
  modify: null,
  annotate: null
)
```

