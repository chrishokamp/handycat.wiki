This page describes the steps needed to add a new language to the HandyCAT platform.  

The resources and models you will need to build depend upon the components and services that are available in the UI. 

The baseline system does not need any language-specific components, because no assistance is available to the user in the platform. 

##### [Adding a Phrase Table](#add_phrase_table)
##### [Building new Language Models](#build_lms)

#### Adding Language Model Typeaheads

Language model typeaheads use a phrase table together with a language model to provide high-quality autocompletion for a segment. For each source phrase, the possible completions are first generated from the phrase table, and then ranked by the language model.

To add a new assistive typeahead for a language, you can:   
(1) use a SRILM language model toge 
(2) use a prefix-lookup lm 

<a name="add_phrase_table"></a>
#### Adding a Phrase Table
(1) get a standard Moses phrase table from somewhere -- Moses provides them for [several European languages](http://www.statmt.org/moses/RELEASE-3.0/models/), or you can build one yourself by training a Moses system. 
(2) you will probably want to filter the phrase table, because we're going to create an in-memory index, and the unfiltered phrase table is unlikely to fit in memory. 
- see [the moses docs](http://www.statmt.org/moses/?n=Moses.SupportTools#ntoc3) for one way to filter phrase tables.
(3) point the language model autocompleter config at your phrase table

<a name="build_lms"></a>
#### Building New Language Models

(1) get the text that will be used to build the language model. The more the better, but we'll be putting the model into memory, so the resulting LM needs to fit into the RAM of the system. Keeping the order of the LM <=5 should help to prevent creating models that are too big.