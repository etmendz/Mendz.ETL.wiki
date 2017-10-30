# DocumentSpecification
Represents and stores the document specification and details.
## Constructors
None.
## Properties
Name | Description
---- | -----------
string Name | Gets or sets the document specification name.
string Address | Gets or sets the document address or path.
string Pattern | Gets or sets the document name pattern.
string Format | Gets or sets the document format name (ex. delimited, positional, xml, etc.).
string Layout | Gets or sets the document layout/schema name.
string Version | Gets or sets the layout/schema version.
string Definition | Gets or sets the document layout/schema definition path.
string IsValidate | Gets or sets an indicator if validation should be performed.
dynamic Details | Gets or sets implementation specific details.
## Methods
None.
## Remarks
Utilizing the DocumentSpecification is the first step to creating configurable ETL ingredients.

- The Name, Format, Layout and Version properties are informational. However, they can be used by the ETL ingredients to handle, for example, processing variations or to support backwards/multi-version compatibility.
- The Address is a piece of information that the adapters can use to reach the document or data source. The Address can be used to store the path/URI of the document. Or, it can be used to store a connection string to a database. Or, depending on the design, perhaps the SQL command/query or the name of a stored procedure.
- The Pattern can be used as a wildcard pattern to find a set of documents. In an entry program, for example, it can be used to set the source adapter's SourceSpecification.Address and the target adapter's TargetSpecification.Address in a loop of Router calls.
- The Definition can be used to store the path of the document's schema definition. This is easy to imagine with XML documents which has a standard XSD. However, you can also have schema definitions for other formats. It can be a new/existing standard. Perhaps it's a serialization of a DataTable metadata. Maybe it's just a regular expression. Or, perhaps, you invented one. The Definition can used by implementations of ValidatorBase to load the schema definition.
- Use IsValidate to indicate if an adapter's Validator should perform validation. It's a way to turn on/off document validation, even if the adapter's Validator is set.
- Details is a dynamic property to which implementation specific values can be set. It can be used to extend the default assumptions of Mendz.ETL. DocumentSpecification.Details can be an ExpandoObject to store configurations that the ETL ingredients may need in order to complete the ETL process. For example, a FlatFile(Source|Target)Adapter may get the Delimiter (comma or tab or semi-colon, etc.) setting in this property. Perhaps, the Details can contain DLL paths for runtime loaded assemblies. These are just ideas. In a nutshell, the Details can represent the configuration that is unique to your ETL solution.

The DocumentSpecification can add configuration-driven capabilities to your ETL solution. It can even be set as just one of the properties in your ETL solution's higher-level representation of ETL configurations and settings.