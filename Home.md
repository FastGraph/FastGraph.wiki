# FastGraph

<img src="images/fastgraph_logo.png" width="128" height="128" style="display: block; margin-left: auto; margin-right: auto" />

## General information

FastGraph provides generic directed/undirected graph data structures and algorithms for .NET.

FastGraph comes with algorithms such as depth first search, breath first search, A* search, shortest path, k-shortest path, maximum flow, minimum spanning tree, etc.

  * [Reflector.Graph Add-in](http://reflectoraddins.codeplex.com/)
  * [Graph#, layout algorithms](http://graphsharp.codeplex.com/)
  * [Jolt.Net, a backing store for a generic finite state machine implementation](http://jolt.codeplex.com)
  * [JSL StyleCop, Custom rules for Microsoft's StyleCop utility](http://jslstylecop.codeplex.com/)
  * [NDepend, codebase macro analysis](http://www.ndepend.com/)
  * [Dependency Viewer](http://dependencyvisualizer.codeplex.com/)


FastGraph supports a wide range of targets for maximal compatibility.

- .NET Standard 1.3+
- .NET Core 1.0+
- .NET Framework 3.5+
- Works under [Unity 3D](Unity3D-Integration)

Supports Source Link

**[Getting started with FastGraph](README)**

## A simple example

This example takes a `DataSet`, builds the graph of tables and constraints from the schema and computes the table topological sort.
This can be useful to figure order to populate a database.

```csharp
var dataSet = new DataSet();             // Get your data set
DataSetGraph graph = dataSet.ToGraph();  // Wraps the dataset into a DataSetGraph
foreach(DataTable table in graph.TopologicalSort()) // Applies a topological sort to the data set graph
{
    Console.WriteLine(table.TableName); // In which order should we delete the tables?
}
```

See also [DataSetGraph](DataSetGraph).

## Packages

FastGraph is available on [NuGet](https://www.nuget.org) in several modules.

[![Nuget Status](https://img.shields.io/nuget/v/fastgraph.svg)](https://www.nuget.org/packages/FastGraph) [FastGraph](https://www.nuget.org/packages/FastGraph) (Core)

    PM> Install-Package FastGraph

[![Nuget Status](https://img.shields.io/nuget/v/fastgraph.serialization.svg)](https://www.nuget.org/packages/FastGraph.Serialization) [FastGraph.Serialization](https://www.nuget.org/packages/FastGraph.Serialization)

    PM> Install-Package FastGraph.Serialization

[![Nuget Status](https://img.shields.io/nuget/v/fastgraph.graphviz.svg)](https://www.nuget.org/packages/FastGraph.Graphviz) [FastGraph.Graphviz](https://www.nuget.org/packages/FastGraph.Graphviz)

    PM> Install-Package FastGraph.Graphviz

[![Nuget Status](https://img.shields.io/nuget/v/fastgraph.data.svg)](https://www.nuget.org/packages/FastGraph.Data) [FastGraph.Data](https://www.nuget.org/packages/FastGraph.Data)

    PM> Install-Package FastGraph.Data

[![Nuget Status](https://img.shields.io/nuget/v/fastgraph.msagl.svg)](https://www.nuget.org/packages/FastGraph.MSAGL) [FastGraph.MSAGL](https://www.nuget.org/packages/FastGraph.MSAGL)

    PM> Install-Package FastGraph.MSAGL

[![Nuget Status](https://img.shields.io/nuget/v/fastgraph.petri.svg)](https://www.nuget.org/packages/FastGraph.Petri) [FastGraph.Petri](https://www.nuget.org/packages/FastGraph.Petri)

    PM> Install-Package FastGraph.Petri

## Where to go next

* [Table of Contents](README)
* [Developer Manual](Developer-Manual)
* [FAQ](FAQ)
