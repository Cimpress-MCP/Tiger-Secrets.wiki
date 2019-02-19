## Base ID

This application requires the value for the configuration key `Secrets:BaseId` to be set. This is intended to be an identifier of the _project_, rather than one of a particular _service_. For example, an ASP.NET Core service and a Lambda Function used as an attached compute resource are likely to want to retrieve the same connection strings (or, at least, the passwords for their connection strings). It would be duplicative and prone to error to have to repeat that connection string in `web-service/development` and `attached-lambda/development`, for example. If these components are part of the same CloudFormation template, provide them the same base secrets ID. Of course, if there are secret values which it would be detrimental to expose to one of the components, do what is necessary to achieve security hygiene.

As a reminder, to specify a value for `Secrets:BaseID` as an environment variable, it must be spelled `Secrets__BaseId`.

## Valid JSON

A key advantage of using Secrets Manager over something like an SSM Parameter Store `SecureString` parameter is that the design of Secrets Manager expects that the values stored therein will be compound values. SSM Parameter Store allows paths to be queried recursively in order to provide the same functionality, though this was more awkward in practice. The default AWS console UI shows a set of keys and values, which Secrets Manager will store internally as a JSON string.

Once JSON is expected, a host of functionality opens up. For example, CloudFormation dynamic references can select a single value from the compound document for use with [the resources that support it][]. This allows decreased configuration complexity and increased synergy between native AWS features and libraries such as this one.

[the resources that support it]: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/dynamic-references.html#template-parameters-dynamic-patterns-resources

## Alternative Key Delimiter

One of the members of the Microsoft.Extensions.Configuration ecosystem is Microsoft.Extensions.Configuration.EnvironmentVariables. This represents configuration as environment variables (natch), which are limited in their format. They must be key/value pairs of a string to a string. This _would_ make it impossible to specify deep configuration values using the library, except that Microsoft.Extensions.Configuration allows configuration to be specified in a flattened-key format. For example, the following JSON document:

```json
{
  "Secrets": {
    "BaseId": "an-application"
  }
}
```

…is equivalent to this one:

```json
{
  "Secrets:BaseId": "an-application"
}
```

(Perhaps you've noticed that this document has used that format above, or that User Secrets creates flattened JSON documents using this format by default.)

But this form, too, is problematic. UNIX-style environment variable names aren't allowed to include the character `:`. An alternative key delimiter was introduced for just this reason. The same configuration as above can be specified on the command-line like this:

```bash
Secrets__BaseId='an-application' dotnet run
```

Similarly, there are situations for which AWS Secrets Manager keys cannot contain colons. For example, CloudFormation dynamic references can only select a key in a JSON-bodied value if that key does not contain a colon – colon is used as the separator for segments of the reference definition. For that reason, Tiger.Secrets also accepts the alternative key delimiter. A secret with the following value:

```json
{
  "Deep__Key": "value"
}
```

…is equivalent to this one:

```json
{
  "Deep:Key": "value"
}
```

…and this one:

```json
{
  "Deep": {
    "Key": "value"
  }
}
```

Though either of the first two forms is probably simpler to administrate.
