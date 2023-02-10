## Format-specific Action Results

Some action result types are specific to a particular format, such as [JsonResult](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.mvc.jsonresult) and [ContentResult](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.mvc.contentresult). Actions can return results that always use a specified format, ignoring a client's request for a different format. For example, returning JsonResult returns JSON-formatted data and returning ContentResult returns plain-text-formatted string data.

## Content negotiation

Content negotiation occurs when the client specifies an [Accept header](https://www.rfc-editor.org/rfc/rfc9110#field.accept). The default format used by ASP.NET Core is [JSON](https://json.org/)

By default, ASP.NET Core supports the following media types:

* application/json
* text/json
* text/plain

## Configure formatters
To configure an app to respect browser accept headers, set the [RespectBrowserAcceptHeader](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.mvc.mvcoptions.respectbrowseracceptheader#microsoft-aspnetcore-mvc-mvcoptions-respectbrowseracceptheader) property to true:

`builder.Services.AddControllers(options =>`
`{`
    `options.RespectBrowserAcceptHeader = true;`
`});`

## Add XML format support

`builder.Services.AddControllers()`
    `.AddXmlSerializerFormatters();`