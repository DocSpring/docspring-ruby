# DocSpring::SplitPdfRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **input** | [**JobSourceInput**](JobSourceInput.md) | The file the job reads. The job shows it as `inputs[0]`. |  |
| **metadata** | **Hash&lt;String, Object&gt;** | Your own data about the job, such as an ID from your app. Up to 50 keys. | [optional] |
| **expires_in** | **Integer** | Seconds after the job finishes until its files are deleted, up to 10 years (315360000), sooner or later than the account's expiry setting. Defaults to the account's expiry setting for the PDF tools, which keeps them until you delete the job when it's off. A job that fails is kept for at least 48 hours. | [optional] |
| **pages_per_file** | **Integer** | Split into files of this many pages (the last one can have fewer). Default 1, a file per page. | [optional] |
| **ranges** | **Array&lt;String&gt;** | One file per range instead, in order, such as `["1-2", "3-z"]`. Pages can be in more than one range. Don't send it with `pages_per_file`. | [optional] |

## Example

```ruby
require 'docspring'

instance = DocSpring::SplitPdfRequest.new(
  input: null,
  metadata: null,
  expires_in: null,
  pages_per_file: null,
  ranges: null
)
```

