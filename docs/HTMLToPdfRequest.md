# DocSpring::HTMLToPdfRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **input** | [**JobSourceInput**](JobSourceInput.md) | The file the job reads. The job shows it as `inputs[0]`. | [optional] |
| **metadata** | **Hash&lt;String, Object&gt;** | Your own data about the job, such as an ID from your app. Up to 50 keys. | [optional] |
| **expires_in** | **Integer** | Seconds after the job finishes until its files are deleted, up to 10 years (315360000), sooner or later than the account's expiry setting. Defaults to the account's expiry setting for the PDF tools, which keeps them until you delete the job when it's off. A job that fails is kept for at least 48 hours. | [optional] |
| **html** | **String** | The page's HTML, with its CSS in `&lt;style&gt;` elements or linked stylesheets. Up to 10 MB. The request body as a whole is limited to 10 MB too, so send a large page as a file in `input` (also up to 10 MB). | [optional] |
| **engine** | [**JobHtmlEngine**](JobHtmlEngine.md) | What converts the page. `standard` (the default) is DocSpring's own engine: fast, and it doesn't run JavaScript. `chromium` prints the page with Chromium, which runs its JavaScript. | [optional] |
| **scale** | **Float** | The scale Chromium prints the page at. Default 1. Only with `engine` `chromium`. | [optional] |
| **header_html** | **String** | HTML printed in each page's top margin. An element with the class `pageNumber`, `totalPages` or `date` gets the page's number, the number of pages or today's date. Give its text a `font-size`. | [optional] |
| **footer_html** | **String** | HTML printed in each page's bottom margin, with the same classes as `header_html`. | [optional] |
| **page_size** | [**JobPageSize**](JobPageSize.md) | The paper size. Default `Letter`. Don't send it with `width` and `height`. | [optional] |
| **width** | **String** | A custom page's width, such as `8.5in` or `210mm`. Send it with `height`. | [optional] |
| **height** | **String** | A custom page's height, such as `11in` or `297mm`. Send it with `width`. | [optional] |
| **landscape** | **Boolean** | Turn the page on its side. Default false. | [optional] |
| **margin** | [**JobPageMargin**](JobPageMargin.md) | The page's margins. Each side's default is `1in`. | [optional] |
| **print_background** | **Boolean** | Print the page's own background (what `html` or `body` sets). Default false. | [optional] |

## Example

```ruby
require 'docspring'

instance = DocSpring::HTMLToPdfRequest.new(
  input: null,
  metadata: null,
  expires_in: null,
  html: null,
  engine: null,
  scale: null,
  header_html: null,
  footer_html: null,
  page_size: null,
  width: null,
  height: null,
  landscape: null,
  margin: null,
  print_background: null
)
```

