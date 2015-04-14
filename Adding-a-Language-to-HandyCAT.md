This page describes the steps needed to add a new language to the HandyCAT platform.  

The resources and models you will need to build depend upon the components and services that are available in the UI. 

The baseline system does not need any language-specific components, because no assistance is available to the user in the platform. 

#### Adding Language Model Typeaheads

Language model typeaheads use a phrase table together with a language model to provide high-quality autocompletion for a segment. For each source phrase, the possible completions are first generated from the phrase table, and then ranked by the language model.

To add a new assistive typeahead for a language, you can:   
(1) use a SRILM language model toge 
(2) use a prefix-lookup lm 