## annotations with Sapienta and NCBO Annotator
The results seem to be relevant but a bit far away from meeting the requirements of helping identifying the relations. But both complement each other in a sensible way. The first step to move forward from current results: creating a set of heuristic rules for identifying a set of important sentences from the annotations. Specifically,
- motivation sentences: the goal/aim of the research 
- methodology sentences: the technical detail settings
- conclusion sentences: the findings/relations

The initial rule set can be manually constructed by following [Christine's guideline](Curation Process). We can further ask Christine to help construct computable rules or use machine learning approaches or combine the above two approaches.

## Train NLP models for the task
Essentially, there are two types of tasks in the NLP pipeline: 1) Named Entity Recognition and 2) Sentence Classification (Sepienta Annotation). It seems inevitable to train models for this particular project (reasons as follows).
- NER: a unique corpus, customised terms/ subsets of existing ontologies
- Sentence Classification: a unique corpus, a different task

## automated highlighting
- terms + annotated entities based learning can only achieve 54% accuracy
- POS tags + above two information on highlighted texts can only achieve up to 58% accuracy
- the next step is to look into subtyping highlights manually to see whether different groups of highlights would help
  * **tests**: `letter fluency tests, category fluency tests, Mini-Mental State, To clarify the neural basis of verbal fluency in AD, Gastrointestinal (GI) dysfunction is one of the most common non-motor symptom of Parkinson's disease, Gastrointestinal dysfunction questionnaire, Mattis Dementia Rating Scale, Clinical Dementia Rating scale, Concept formation, abstract link between dissimilar objects or thoughts by extracting their meaningful common characteristics`
  * **subtypes of mental illness:** `The diagnosis of other types of dementia, Parkinson’s disease with dementia, progressive supra-nuclear palsy, normal pressure hydrocephalus`
  * **experiment settings**: `20 patients, the UK Parkinson's Disease Society Brain Bank Clinical diagnostic criteria, 15 elderly community!dwelling individuals of comparable age and educational backgrou`
  * **useful information/conclusion**: `The most common GI symptoms reported prior to the surgery were: constipation 95% it occurred in all patients, the present study, bilateral STN-DBS significantly improved gastric motility in PD, smaller in the AD patients`