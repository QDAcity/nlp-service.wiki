# nlp-service
nlp-service is a webservice for natural language processing. Currently it's sole purpose is creating recommendations for glossary generation in [qdacity](https://qdacity.com/). 
## Architecture
The service consists of three packages: 
1. api: defining the webinterface
2. model: implementation of the data model
3. nlp: implementation of the actual language processing
## Usage
There is only one endpoint exposed: 
1. "POST recommendations/create" expects a json formatted request in the form of
`{ "text": "$insert text to be processed"}` and returns a list of recommended glossary terms based on the text. 
## Natural Language Processing
The processing uses the [stanford core nlp](https://stanfordnlp.github.io/CoreNLP/) for tokenization and the creation of dependency trees and [DISCO](https://github.com/linguatools/disco) extract word frequencies from reference text corpora. 
The pipeline first applies some filters to glossary term candidates to reduce their number, then assigns (and further modifies) a confidence value to each candidate to decide which candidates are recommended. 
Current Steps of the pipeline are:
1. Filtering:
 * Restrict possible glossary term candidates to noun phrases
 * Remove noun phrases that do not contain a noun (e. g. I, me etc.)
 * Restrict the words in term candidates: consider only nouns (nn*), attribute adjectives (adja), verbs (vb*) and named entities (ne)
 * Size filtering: Consider only noun phrases with less words than a given value.
2. Confidence Value Generation: 
 * assign a confidence value based on the specificity of each term. If a term's occurrence rate is high compared to reference text corpus, it gets a high confidence value and vice versa.
However, the service is still in the development, so the pipeline is far from its final state.
### Pipeline steps not yet tested

### Pipeline Steps Tested and Rejected

