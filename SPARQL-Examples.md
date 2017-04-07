
Here, we outline selected application scenarios for LIDIOMS.

**Gathering idioms by definitions**

The first use case for our data set is exploratory in nature. Machine translation agents are commonly in need of expressions that have a certain meaning. Using a simple SPARQL query over LIdioms enables these potential agents to easily find idioms which contain a keyword of choice. 

For example, \autoref{lst:lst2} shows a SPARQL query for retrieving English, Italian and Russian idioms which contains the verb > to deceive in their definitions. 

    SELECT ?label ?definition
     WHERE { 
             ?idiom rdfs:label ?label.
             ?idiom ontolex:sense ?sense.
             ?sense ontolex:isLexicalizedSenseOf ?concept.
             ?concept skos:definition ?definition.
    FILTER(bif:contains(?definition, "deceive")) .
    FILTER( lang(?label) = "it" || lang(?label) = "en" || lang(?label) = "rus" ).}

**Idioms usage per area**
LIdioms provides information about the place of usage of each idiom. For instance, the idiom "it's raining cats and dogs" has English as its language property and comes from England.
By being aware of the place of origin of an idiom, translators are now empowered to translate an idiom to the right idiom for a given target group.  
The following SPARQL query retrieves all idioms from England.    

    SELECT ?idiom ?label
     WHERE { 
        ?idiom rdfs:label ?label;
             lexvo:usedIn dbr:England .
    }

**Translating across languages**

Another important use of LIdioms is to retrieve indirect translations. By indirect translation, we mean a translation which is based on another translation. Nevertheless, the power of RDF representation of LIdioms enables the induction of indirect translations through the English translations.
For example, the SPARQL query below first finds the English translation of the German idiom "Zwei Fliegen mit einer Klappe schlagen", then it retrieves Russian idioms with equivalent English translations.

    SELECT  ?idiom
     WHERE { 
       ?i rdfs:label "zwei fliegen mit einer klappe schlagen"@de; 
           ontolex:sense ?sense.  
       ?trans vartrans:source ?sense;
           vartrans:target ?target.
       ?transind vartrans:target ?target;
           vartrans:source ?source.
       ?lex ontolex:sense ?source;
           rdfs:label    ?idiom.
    FILTER( lang(?idiom) = "rus" ).
    }

**Third-party uses:** 

**Retrieving More Information through Links.**

LIdioms is linked to other data sets, from which we are able to retrieve additional idiom-related information.
For example, the SPARQL query below for retrieving a given part-of-speech tag of the English idiom ``out of the blue" from the same resource exists in DBnary.

    SELECT ?pos
        WHERE { 
          ?idiom rdfs:label "out of the blue"@en;
               owl:sameAs ?ext_idiom.
        SERVICE <http://kaiko.getalp.org/sparql> {
           SELECT ?ext_idiom ?pos WHERE{
              ?ext_idiom dbnary:partOfSpeech ?pos
            }
        }
    }