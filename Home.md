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
 * assign a confidence value based on the specificity of each term. If a term's occurrence rate is high compared to reference text corpus, it gets a high confidence value and vice versa. Currently the terms occurrence rate is defined by the highest tf*idf value of its components.
However, the service is still in the development, so the pipeline is far from its final state.
### Pipeline steps not yet tested
* remove duplicates / subterms of other terms: duplicate removal should be straightforward, but to remove subterms we need to decide which term to remove and which to keep.
* evaluate cooccurrence of a terms words: a term consisting of words that often occur in together could indicate a technical term. On the other hand, a low cooccurrence rate points to a high specifity of the term as a whole. Maybe experimenting with these cooccurences is worth a try. 
* Not really a pipeline step, but it would be nice to give a theoretical foundation to the classification of terms as keywords or non-keywords: My first approach would be to identify more features and apply naive bayes on these features, but I first need to invest more thoughts in how to model the class conditional densities. 
### Pipeline Steps Tested and Rejected

