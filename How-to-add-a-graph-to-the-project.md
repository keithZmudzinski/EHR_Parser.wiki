This page goes over the process of adding and integrating a language graph into the existing project.

Before we begin, you should have:
1. A completed graph constructed in the Unitex Visual IDE.
2. The project source code downloaded.

The API stores its graphs in the `ehrp-api-master/resources/Grammars` directory.
Place your completed graph's .grf and .fst2 files into the `Grammars` directory.

The API stores a list of all the dictionaries and ontologies it uses in `ehrp-api-master/resources/DictsAndOntologies.json`.
Open this file, and double check that all the dictionaries that you want your graph to use are present.
If you want to use a dictionary that is not present, see the 'How to add a dictionary' page (pending).

The API stores a list of all the grammars that it uses in `ehrp-api-master/resources/GrammarDictionaryParsingFunction.json`.
Each entry in this file contains two mandatory pieces of information:
  + The name of the .fst2 file to use
  + The name of the parsing function responsible for parsing the results of this .fst2 file when the .fst2 file is applied to text.
A third optional piece of information is if the graph is a sub-graph of another graph already in-use by the API.
This is necessary to ensure all graphs are called, and none are overlooked in the master graph.

Inside `GrammarDictionaryParsingFunction.json`, you need to add an entry for your graph.
Just add your new graph's entry to the bottom of the existing list.
For example, if a graph is named 'foo.fst2', and it is not a subgraph, then we would add:
```
{
  "grammar": "foo.fst2",
  "parsing_function": "fooParser"
}
```

In the example above, we've designated a parsing function "fooParser" to handle the results of "foo.fst2". However, "fooParser" doesn't exist! We must construct this function to handle our newly added graph. As the designers of this graph, we know it most intimately, and so are perfectly equipped to construct this function.

To be continued at a later date... (probably tomorrow)


