The `MediaTypeFormatter` will need to be registered with ASP.NET Web API, in your `WebApiConfig.cs` at the following code to the `Register` method:

    config.Formatters.Add(new YamlMediaTypeFormatter()); 
