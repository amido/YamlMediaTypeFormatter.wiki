# Configure the YAML MediaTypeFormatter
`YamlMediaTypeFormatter` utilizes `YamlDotNet` internally to perform YAML Serialization and Deserialization, both serialization and deserialization can be controlled using the following public properties:

 - `SerializationOptions`: Settings controlling various features of the YAML Serializer including Aliases and JSON Compatibility.
 - `NamingConvention`: Control over the naming convention of keys during serialization and deserialization, either draw from the existing pool of naming conventions or roll your own.
 - `ObjectFactory`: Control over the objects created during deserialization.
 - `IgnoreUnmatched`: Enables the passing over unmatched keys when deserialzing to a type.