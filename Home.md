Match is a runtime interface for configuring and populating match-action tables in an underlying packet processing pipeline. Match controls the following 5 aspects of a pipeline:
* 'Match':  Match conditions that this pipeline matches on
* 'Action':  Actions that can be applied by this pipeline
* 'Table':  Table structure of the pipeline (ordering, sizing, and capabilities)
* 'Config':  Configuration of the pipeline
* 'Headers':  The parse tree of the pipeline, to concisely define the packet input

Match can be driven from either the command line tool (simply called 'match') or from an application.  

* [[Overview]]
* [[Build]]
* [[Test Tool]]
* [[OvS Integration]]
* [[Example 1]]
* [[Example 2]]
* [[Example 3]]