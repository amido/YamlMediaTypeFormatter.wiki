# YAML isn't well suited to APIs, you know that right?
Yes, I know.

#So why did you build this?
Mainly, because I can. It has been a though provoking exercise in creating a `MediaTypeFormatter` in ASP.NET WebAPI.  Secondarily because it gives users of my API one more way of accessing the data, as an example by using `curl` or `wget` to download a response from the API and then using `shyaml` to extract data from the file.

When considering the consumers of our APIs it becomes an even more compelling case when you realize that the data was originally stored in YAML format, in this case YAML is the natural format to access data for these developers, testers and business analysts.

# Okay... I still really think this is a bad idea!
That's not a question, but it is fine to feel that way. I really recommend you have a look at the [Headspace App](https://www.headspace.com/) available for both iOS and Android to help you find peace.

# When I serialized my object models manually using `YamlDotNet`, the output is different, what gives?
I set some defaults, mainly the `SerializationOptions.DisableAliases` to prevent errant `&o0`, `&o1`, etc. markup from being emitted.