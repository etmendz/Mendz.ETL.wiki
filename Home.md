# Welcome to the Mendz.ETL wiki!
Provides APIs for developing extract, transform and load (ETL) solutions.
## Announcements
Date | Description
---- | -----------
11/7/2017 | Released v1.2.1.
11/4/2017 | Released v1.2.0.<br />*Added Mendz.ETL.Common and IData\* interfaces. Breaking change in TargetAdapterBase. Abstract LoadOutput() method signature changed to accept IEnumerable&lt;string&gt;, allowing for better, more flexible and resource effective codes.*
10/27/2017 | Released v1.1.1.
10/26/2017 | Released v1.1.0.<br />*Breaking change in IMapper. Renamed OnMapp\* events to OnTransform\* events. Done for method-event naming consistency.*
10/24/2017 | Released v1.0.0.
## Namespaces
### Mendz.ETL
#### Contents
Name | Description
---- | -----------
[Router](https://github.com/etmendz/Mendz.ETL/wiki/Router) | The ETL router that provides methods to execute the ETL.
[DocumentSpecification](https://github.com/etmendz/Mendz.ETL/wiki/DocumentSpecification) | Represents a document specification and details.
[SourceAdapterBase](https://github.com/etmendz/Mendz.ETL/wiki/SourceAdapterBase) | The base source adapter.
[MapperBase](https://github.com/etmendz/Mendz.ETL/wiki/MapperBase) | The base mapper.
[TargetAdapterBase](https://github.com/etmendz/Mendz.ETL/wiki/TargetAdapterBase) | The base target adapter.
[ValidatorBase](https://github.com/etmendz/Mendz.ETL/wiki/ValidatorBase) | The base validator.
[JoinerBase](https://github.com/etmendz/Mendz.ETL/wiki/JoinerBase) | The base joiner.
ISourceAdapter | Defines a source that extracts input.
IMapper | Defines a mapper that transforms inputs to outputs.
ITargetAdapter | Defines a target that loads output.
IValidator | Defines a validator.
IJoiner | Defines a joiner.
ITargetable | Defines a targetable source.
ISourceable | Defines a sourceable target.
ETLSourceAdapterEventHandler | Represents a source adapter event handler.
ETLSourceAdapterEventArgs | Represents a source adapter event argument.
ETLMapperEventHandler | Represents a mapper event handler.
ETLMapperEventArgs | Represents a mapper event argument.
ETLTargetAdapterEventHandler | Represents a target adapter event handler.
ETLTargetAdapterEventArgs | Represents a target adapter event argument.
ETLValidatorEventHandler | Represents a validator event handler.
ETLValidatorEventArgs | Represents a validator event argument.
ETLSourceAdapterException | Represents a source adapter exception.
ETLMapperException | Represents a mapper exception.
ETLTargetAdapterException | Represents a target adapter exception.
ETLValidatorException | Represents a validator exception.
ETLJoinerException | Represents a joiner exception.
IDataConverter | Defines a data converter.
IDataFilter | Defines a data filter.
IDataJoiner | Defines a data joiner.
IDataMaker | Defines a data maker.
IDataSplitter | Defines a data splitter.
### Mendz.ETL.Common
#### Contents
Name | Description
---- | -----------
FullSourceAdapter | Represents a full extract source adapter.
FullTargetAdapter | Represents a full load target adapter.
LineSourceAdapter | Represents a line source adapter.
LineTargetAdapter | Represents a line target adapter.
PassThroughMapper | Represents a pass through mapper.
EmptyDataFilter | Represents an empty data filter.
## Basic Steps
1. Create a source adapter. Derive from SourceAdapterBase and implement the ExtractInput() abstract method. Ex. use SourceSpecification.Address to open the file to extract/read from.
2. Create a mapper. Derive from MapperBase and implement the TransformInputToOutput() abstract method.
3. Create a target adapter. Derive from TargetAdapterBase and implement the LoadOutput() abstract method. Ex. use TargetSpecification.Address to open the file to load/write to.
4. Create a program to initialize your source adapter, mapper and target adapter, and execute the ETL.  
    a. Initialize the source adapter and its SourceSpecification. Ex.: set SourceSpecification.Address to the path of the file to extract/read from.  
    b. Initialize the mapper. Set any properties needed by your mapper implementation...  
    c. Initialize the target adapter and its TargetSpecification. Ex.: set TargetSpecification.Address to the path of the file to load/write to.  
    d. Call: Router.Route(source, mapper, target);
## Examples
### Up a Notch 
If you created your adapters and mappers to be configurable so that they can work on various documents, ETL development can become something like this (assuming you created your own XmlSourceAdapter, XsltMapper and XmlTargetAdapter; and let's say, for example, that you also created XsdValidator, an implementation of ValidatorBase):
1. Create the source's XSD.
2. Create the mapper's XSLT.
3. Create the target's XSD.
4. Create a program that can accept the source path, target path, source XSD path, mapper XSLT path and target XSD path.  
    a. Initialize an XmlSourceAdapter, its Validator (an instance of XsdValidator) and its SourceSpecification. Ex. set SourceSpecification.Address to the source path, SourceSpecification.Definition to the source XSD path and SourceSpecification.IsValidate = true.  
    b. Initialize an XsltMapper and assign the mapper XSLT path to it.  
    c. Initialize an XmlTargetAdapter, its Validator (an instance of XsdValidator) and its TargetSpecification. Ex. set TargetSpecification.Address to the target path, TargetSpecification.Definition to the target XSD path and TargetSpecification.IsValidate = true.  
    d. Call: Router.Route(source, mapper, target);

If your program (step #4 above) is generic enough, you can re-use it for any XML transformation needs for as long as you have the XSDs and XSLTs ready. Thus, future ETL development will be focused on just steps #1, #2 and #3, and in creating jobs that will pass the appropriate parameters to your generic program, for example.
### Any-to-Any Scenario
If you want your XML source transformed to a flat file, you can create a FlatFileTargetAdapter. Then, ETL development can become something like this:
1. Create the source's XSD.
2. Create the mapper's XSLT, which should output the flat file compatible result.
3. Create a program that can accept the source path, target path, source XSD path and mapper XSLT path.  
    a. Initialize an XmlSourceAdapter, its Validator (an instance of XsdValidator) and its SourceSpecification. Ex. set SourceSpecification.Address to the source path, SourceSpecification.Definition to the source XSD path and SourceSpecification.IsValidate = true.  
    b. Initialize an XsltMapper and assign the mapper XSLT path to it.  
    c. Initialize a FlatFileTargetAdapter and its TargetSpecification. Ex. set TargetSpecification.Address to the target path.  
    d. Call: Router.Route(source, mapper, target);

If your program (step #3 above) is generic enough, you can re-use it for any XML to flat file transformation needs for as long as you have the XSDs and XSLTs ready. Thus, future ETL development will be focused on just steps #1 and #2, and in creating jobs that will pass the appropriate parameters to your generic program, for example.
## Invent
Mendz.ETL is an API library. It is as raw as raw can get. However, it can be as big as what you build on top of it. You can use Mendz.ETL to establish ETL development processes for yourself, for your team, for your services, or for your organization. You can also use Mendz.ETL to create simple or advanced ETL solutions, products and even their SDKs. Mendz.ETL is an invitation to innovate.
## Download
[NuGet package](https://www.nuget.org/packages/Mendz.ETL/)
