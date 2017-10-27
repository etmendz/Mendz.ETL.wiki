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
ETLMapperEventHandler OnTransforming | Raised before the input is transformed to an output.
ETLMapperEventHandler OnTransformed | Raised after the input is transformed to an output.
ETLMapperEventHandler OnMapperEnd | Raised when the mapper ends.
## Remarks
The Transform() implementation performs the following:
1. If set, raises OnMapperStart.
2. For each input:  
    a. If set, raises OnTransforming.  
    b. Calls TransformInputToOutput().  
    c. If set, raises OnTransformed.  
    d. Yields the output.
3. If set, raises OnMapperEnd.