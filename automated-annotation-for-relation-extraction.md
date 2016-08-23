## annotations with Sapienta and NCBO Annotator
The results seem to be relevant but a bit far away from meeting the requirements of helping identifying the relations. But both complement each other in a sensible way. The first step to move forward from current results: creating a set of heuristic rules for identifying a set of important sentences from the annotations. Specifically,
- motivation sentences: the goal/aim of the research 
- methodology sentences: the technical detail settings
- conclusion sentences: the findings/relations

The initial rule set can be manually constructed by following [Christine's guideline](Description of Manual Curation Process - from Christine). We can further ask Christine to help construct computable rules or use machine learning approaches or combine the above two approaches.

## Train NLP models for the task
Essentially, there are two types of tasks in the NLP pipeline: 1) Named Entity Recognition and 2) Sentence Classification (Sepienta Annotation). It seems inevitable to train models for this particular project.
- NER: a unique corpus, customised terms/ subsets of existing ontologies
- Sentence Classification: a unique corpus 