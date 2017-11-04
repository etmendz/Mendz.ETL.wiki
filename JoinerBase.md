# JoinerBase
The base joiner.
## Constructors
None.
## Properties
None.
## Inherited Properties
Name | Description
---- | -----------
DocumentSpecification JoinedSourcesSpecification | Get or sets the joined sources specification.
## Methods
None.
## Abstract Methods
Name | Description
---- | -----------
IEnumerable&lt;string&gt; Join(IList&lt;ISourceAdapter&gt; sources) | Joins inputs from a collection of source adapters.
## Remarks
A joiner extracts, queries and joins multiple sources to a new mappable input.

Implementations should manage how sources are queried and joined without using up memory.

Note that the joiner is provided a list of source adapters. It is an option to use a source's Extract() method to read its contents. Because the sources' SourceDefinitions are available, it is also an option to skip a source's Extract() method and perform custom extraction/reading techniques. Doing so can mean that the source adapter's events may not get triggered, unless those events are explicitly triggered in the implementation.

The new input should be returned as an enumerable/iterable string.