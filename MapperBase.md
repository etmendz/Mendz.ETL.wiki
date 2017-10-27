# MapperBase
The base mapper.
## Constructors
None.
## Properties
None.
## Methods
None.
## Abstract Methods
Name | Description
---- | -----------
string TransformInputToOutput(string, DocumentSpecification, DocumentSpecification) | Transforms the input to the output.
## Inherited Methods
Name | Description
---- | -----------
IEnumerable&lt;string&gt; Transform(IEnumerable&lt;string&gt;, DocumentSpecification, DocumentSpecification) | Raises mapper events and calls TransformInputToOutput().
## Inherited Events
Name | Description
---- | -----------
ETLMapperEventHandler OnMapperStart | Raised when the mapper starts.
ETLMapperEventHandler OnMapping | Raised before the input is mapped to an output.
ETLMapperEventHandler OnMapped | Raised after the input is mapped to an output.
ETLMapperEventHandler OnMapperEnd | Raised when the mapper ends.
## Remarks
The Transform() implementation performs the following:
1. If set, raises OnMapperStart.
2. For each input:  
    a. If set, raises OnMapping.  
    b. Calls TransformInputToOutput().  
    c. If set, raises OnMapped.  
    d. Yields the output.
3. If set, raises OnMapperEnd.