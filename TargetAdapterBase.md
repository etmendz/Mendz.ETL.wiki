# TargetAdapterBase
The base target adapter.
## Constructors
None.
## Properties
None.
## Inherited Properties
Name | Description
---- | -----------
DocumentSpecification TargetSpecification | Get or sets the target document specification.
IValidator TargetValidator | Gets or sets the target validator.
## Methods
None.
## Abstract Methods
Name | Description
---- | -----------
void LoadOutput(IEnumerable&lt;string&gt;) | Loads the output to the target.
## Inherited Methods
Name | Description
---- | -----------
void Load(IEnumerable&lt;string&gt;) | Raises target adapter events, calls LoadOutput() and validates the target.
## Inherited Events
Name | Description
---- | -----------
ETLTargetAdapterEventHandler OnTargetAdapterStart | Raised when the target adapter starts.
ETLTargetAdapterEventHandler OnLoading | Raised before the output is loaded to the target.
ETLTargetAdapterEventHandler OnLoaded | Raised after the output is loaded to the target.
ETLTargetAdapterEventHandler OnTargetAdapterEnd | Raised when the target adapter ends.
## Remarks
The Load() implementation performs the following:
1. If set, raises OnTargetAdapterStart.
2. For each output:  
    a. If set, raises OnLoading.  
    b. Calls LoadOutput().  
    c. If set, raises OnLoaded.  
3. If set, calls TargetValidator.Validate(TargetSpecification).
4. If set, raises OnTargetAdapterEnd.