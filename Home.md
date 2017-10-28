# Welcome to the Mendz.ETL wiki!
Provides APIs for developing extract, transform and load (ETL) solutions.
## Announcements
Date | Description
---- | -----------
10/27/2017 | Released v1.1.1.
10/26/2017 | Released v1.1.0.<br />*Breaking change in IMapper. Renamed OnMapp\* events to OnTransform\* events. Done for method-event naming consistency.*
10/24/2017 | Released v1.0.0.
## Namespace
Mendz.ETL
### Contents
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
## Download
[NuGet package](https://www.nuget.org/packages/Mendz.ETL/)
