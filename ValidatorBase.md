# ValidatorBase
The base validator.
## Constructors
None.
## Properties
None.
## Inherited Properties
Name | Description
---- | -----------
bool IsThrowValidationException | Gets or sets whether validation exceptions are thrown or suppressed.
## Methods
None.
## Abstract Methods
Name | Description
---- | -----------
bool ValidateDocument(DocumentSpecification) | Validates the document. 
## Inherited Methods
Name | Description
---- | -----------
bool Validate(DocumentSpecification) | If the document specification's IsValidate is true, calls ValidateDocument() to validate the document. Otherwise, the document is assumed valid.
## Inherited Events
Name | Description
---- | -----------
ETLValidatorEventHandler OnValidating | Raised when validating a document.
ETLValidatorEventHandler OnValidated | Raised after validating a document.
## Remarks
The Validate() implementation performs the following:
1. If document specification's IsValidate is false, return true.
2. If document specification's IsValidate is true:  
    a. If set, raises OnValidating.  
    b. Calls ValidateDocument().  
    c. If set, raises OnValidated.  
3. If exception is thrown:  
    a. If IsThrowValidationException is true, rethrows the exception.  
    b. If IsThrowValidationException is false, sets an ETLValidatorEventArgs instance's Exception property to the exception thrown, and IsValid property to false. Implementers are encouraged to set an OnValidated event handler, which can evaluate and act on its ETLValidatorEventArgs instance's Exception and IsValid properties.

By default, IsThrowValidationException is false, which is designed to let the validators and adapters complete their respective event sequences. ETLSourceAdapterEventArgs and ETLTargetAdapterEventArgs have the IsValid property which is set after calling Validate(). The adapter's event handlers can evaluate the IsValid property to perform status relevant operations (ex. cleanup, rollback, etc.).