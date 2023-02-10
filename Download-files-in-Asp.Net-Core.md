## Configure file type
in order to configure file type we should add bellow service to our container:

`services.AddSingleton<FileExtensionContentTypeProvider>();`

## Use in Controller 

  `  public class FileController : ControllerBase`
    `{`

        `FileExtensionContentTypeProvider file;`

        `public FileController(FileExtensionContentTypeProvider file)`

        `{`
           `this.file = file;`
        `}`

        `[HttpGet("fileId")]`

        `public ActionResult GetFile(string fileId)`

        `{`

            `var path = "/File/MyFile.pdf";`

            `if (!System.IO.File.Exists(path))`

            `{`
                `return NotFound(); //404`
            `}`

            `var bytes = System.IO.File.ReadAllBytes(path); //convert to byte`

            `if (!file.TryGetContentType(path , out var contentType))`

            `{`
                `contentType = "application/octet-stream";`
            `}`

            `return File(bytes, contentType, Path.GetFileName(path));`

         `}`
    `}`