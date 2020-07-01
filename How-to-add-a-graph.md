This page goes over the process of adding and integrating a language graph into the existing project.

#### Summary
1. Place graph's .fst2 and .grf files into the `Grammars` directory
2. Add graph to `GrammarParsingFunction.json`
3. Add parsing function to `ConceptParser.py`
4. Update master graph

#### Pre-requisites
Before we begin, you should have:
1. A completed graph constructed in the Unitex Visual IDE.

#### Instructions begin

The API stores its graphs in the `ehrp-api-master/resources/Grammars` directory.
___
**DO:** Place your completed graph's .grf and .fst2 files into the `Grammars` directory.
___

The API stores a list of all the dictionaries and ontologies it uses in `ehrp-api-master/resources/DictsAndOntologies.json`.
Open this file, and double check that all the dictionaries that you want your graph to use are present.
If you want to use a dictionary that is not present, see the [How to add a dictionary](https://github.com/keithZmudzinski/EHR_Parser/wiki/Adding-a-dictionary) page.

The API stores a list of all the grammars that it uses in `ehrp-api-master/resources/GrammarParsingFunction.json`.
Each entry in this file contains two mandatory pieces of information:
  + The name of the .fst2 file to use
  + The name of the parsing function responsible for parsing the results of this .fst2 file when the .fst2 file is applied to text.

There is a third optional piece of information:
  + If the graph is a sub-graph of another graph already in-use by the API.
    + This is necessary to ensure all graphs are called, and none are overlooked in the master graph.
___
**DO:** Inside `GrammarParsingFunction.json`, you need to add an entry for your graph.
Just add your new graph's entry to the bottom of the existing list.
For example, if a graph is named 'foo.fst2', and it is a sub-graph, then we would add:
```
{
  "grammar": "foo.fst2",
  "parsing_function": "fooParser",
  "sub_graph": "True"
}
```
If 'foo.fst2' is not a sub-graph, the "sub_graph": "True" can be ommitted.
___
In the example above, we've designated a parsing function, "fooParser", to handle the results of "foo.fst2". However, "fooParser" doesn't exist! We must construct this function to handle our newly added graph. As the designers of this graph, we know it most intimately, and so are perfectly equipped to construct this function.


The API uses the ConceptParser class to handle grammar specific actions. The ConceptParser class is located in `ehrp-api-master/ConceptParser.py`.<br>
We need to tell ConceptParser how to handle our newly added graph. To do this, we simply add a member function of the same name as designated in `GrammarParsingFunction.json`.
___
**DO:** Add the parsing function at the bottom of `ConceptParser.py`. It needs to accept 4 arguments in total: self, contexts, id_dict, and onto_dict.
+ self: instance of class ConceptParser
+ contexts: The output of the associated graph after being applied to text.
+ id_dict: A dictionary where the keys are all terms in every ontology the API uses, all in lowercase. The values are the identifier of that term in an ontology.
+ onto_dict: A dictionary where the keys are all terms in every ontology the API uses, all in lowercase. The values are the names of the ontology that holds the associated key term.
+ Note: id_dict and onto_dict are supposed to be used in tandem. For a given term, id_dict provides that term's identifier, and onto_dict provides the ontology that identifier is used with.
___
Every parsing function (except for the masterParser) returns a dictionary. This dictionary looks like:
```
{
    name: '<name>',
    instances: [
        {
            <nameOfAttribute1>: '<value>',
            <nameOfAttribute2>: '<value>',
            ...
            <nameOfLastAttribute>: '<value>'
        },
        ...
    ]
}
```

+ name: The name of the terms/objects the graph extracts from text. This should be singular e.g. 'drug' instead of 'drugs'.
+ instances: A list of all the instances of the terms/objects the graph extracts from the text. These instances can have any attribute you want, but each instance must have the same attributes as all other instances.

#### Sub-graphs
Let's say you make a graph that searches for prescription dosages e.g. '10mg of Tylenol daily'. As part of this graph you make a graph that searches for drug names. You want to expose both the functionality of searching for the dosage as well as drugs names individually. <br>
To do this, you must add both graphs in the manner described above, making sure to designate the sub-graph as "sub_graph": "True" in `GrammarParsingFunction.json`

#### Master graph
The master graph combines all the top-level graphs (non-sub-graphs) in the API into one large graph.  This large graph and the designated sub-graphs are individually ran on the input text. This provides a fast method of applying all the graphs in the API.

___
**DO:** After adding your grammar, you must update this master graph to include your grammar. This must be done in the Unitex Visual IDE.
+ Open the master.grf located in `graph_sources/master.grf`.
+ Using the same scheme as the other graphs inside master.grf, add your graph.
+ Make sure the output is typed correctly, otherwise errors will occur.
+ All graphs inside the master graph use the '\_\_ParsingFunction\_\_' delimiter.
+ Compile the modified master graph and replace the old master.grf and master.fst2 files in `Grammars` with the updated versions.
___
Adding a graph to the master graph only applies to top-level graphs. No additional steps are needed for sub-graphs.

