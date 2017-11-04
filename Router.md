# Router
The ETL router.
## Properties
None.
## Methods
Name | Description
---- | -----------
void Route(ISourceAdapter, IMapper, ITargetAdapter) | Routes the source via mapper to target.
void ChainRoute(ISourceAdapter, IList&lt;(IMapper, ITargetAdapter)&gt;) | Chain routes the source via mapper to target, then chains the result to a mapper/target pair, then to another mapper/target pair, etc. until all mapper/target pairs are consumed.
void MergeRoute(IList&lt;(ISourceAdapter, IMapper)&gt;, ITarget) | Merge routes a collection of source/mapper pairs to a target.
void SplitRoute(ISourceAdapter, IList&lt;(IMapper, ITargetAdapter)&gt;) | Split routes a source to a collection of targets.
void JoinRoute(IJoiner, IList&lt;ISourceAdapter&gt;, IMapper, ITargetAdapter) | Joins a collection of sources then routes the result via mapper to target.
void JoinSplitRoute(IJoiner, IList&lt;ISourceAdapter&gt;, IList&lt;(IMapper, ITargetAdapter)&gt;) | Joins a collection of sources then split routes the result to a collection of targets.
## Remarks
Using Mendz.ETL, you create the ingredients by implementing source adapters, mappers, target adapters, validators and joiners. The Router provides the basic set of methods to put these ingredients together and execute the ETL.

The most basic is to **Route()** the ingredients, which is internally a simple call to target.Load(mapper.Transform(source.Extract(source), ...)).

Use **ChainRoute()** when you want to chain the ETL. This means that the target is used as a source to a next target, which is then the source to the next, and so on. The requirement here is that the targets are ISourceable, which allows the target to return its ISourceAdapter counterpart. If a target is not ISourceable, it breaks the chain, and the method exits normally.

Use **MergeRoute()** when you want to merge multiple sources to a single target. Each source should be paired with a mapper that returns an output compatible with the target.

Use **SplitRoute()** when you want to extract a source and broadcast the inputs to multiple targets. This method internally implements a producer-consumer pattern. Each source.Extract() inputs are added to blocking collection instances, each of which is assigned to its target.Load(mapper.Transform(), ...) consumer Task. SplitRoute() waits for all tasks to finish.

Use **JoinRoute()** when you want to join sources and map the result to a target. The joiner performs the "magic". IJoiner implementations extracts sources and then evaluates, queries and "joins" the results to a mappable input.

Use **JoinSplitRoute()** when you want to join sources and then broadcast the joined inputs to multiple targets. This method internally implements a producer-consumer pattern. Each joined inputs are added to blocking collection instances, each of which is assigned to its target.Load(mapper.Transform(), ...) consumer Task. JoinSplitRoute() waits for all tasks to finish.