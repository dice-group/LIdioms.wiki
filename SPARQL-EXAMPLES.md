\section{Use Cases}
\label{sec:uses}
In this section, we outline selected application scenarios for our data set. \autoref{lst:lst2}, \autoref{lst:lst3} and \autoref{lst:lst4} illustrate different facets of how \lids can support translation use cases. 
%\lids contains a significant number of instances of concepts, places and translations. 
%Thus, multilingual idioms along with their definitions concerning about a specific information can be easily retrieved from our data set. 
%Moreover, the aligned multilingual representation allows searching for idioms with the same meaning across different languages.

\subsection{Gathering idioms by definitions}
The first use case for our data set is exploratory in nature. 
Machine translation agents are commonly in need of expressions that have a certain meaning. Using a simple SPARQL query over \lids enables these potential agents to easily find idioms which contain a keyword of choice. 
For example, \autoref{lst:lst2} shows a SPARQL query for retrieving English, Italian and Russian idioms which contains the verb \emph{``to deceive''} in their definitions. 

\begin{lstlisting}[label=lst:lst2, float=htb, style=sparql, numbers=left, numberstyle=\tiny, 
caption=Idioms definitions that contains the same verb in (i) English (ii) Italian and (iii) Russian.]
SELECT ?label ?definition
WHERE { 
        ?idiom rdfs:label ?label.
        ?idiom ontolex:sense ?sense.
        ?sense ontolex:isLexicalizedSenseOf ?concept.
        ?concept skos:definition ?definition.
FILTER(bif:contains(?definition, "deceive")) .
FILTER( lang(?label) = "it" || lang(?label) = "en" || lang(?label) = "rus" ).}

\end{lstlisting}

\subsection{Idioms usage per area}
\lids provides information about the place of usage of each idiom. For instance, the idiom \emph{``it's raining cats and dogs"} has English as its language property and comes from England.
By being aware of the place of origin of an idiom, translators are now empowered to translate an idiom to the right idiom for a given target group.  
\autoref{lst:lst3} shows a SPARQL query which retrieves all idioms from England.    

\begin{lstlisting}[label=lst:lst3, float=htb, style=sparql, numbers=left, numberstyle=\tiny, 
caption=All idioms coming from England.]
SELECT ?idiom ?label
WHERE { 
   ?idiom rdfs:label ?label;
             lexvo:usedIn dbr:England .
}
\end{lstlisting}
\subsection{Translating across languages}

Another important use of \lids is to retrieve \emph{indirect translations}. By indirect translation we mean a translation which is based on another translation. Nevertheless, the power of RDF representation of \lids enable the induction of indirect translations through the English translations.
For example, the SPARQL query in \autoref{lst:lst4} first finds the English translation of the German idiom \emph{"Zwei Fliegen mit einer Klappe schlagen"}, then it retrieves Russian idioms with equivalent English translations.

\begin{lstlisting}[label=lst:lst4, float=htb, style=sparql, numbers=left, numberstyle=\tiny, 
caption=Indirect translation.]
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
\end{lstlisting}

\subsection{Third-party uses: Retrieving More Information through Links}

\lids is linked to other data sets, from which we are able to retrieve additional idiom-related information.
For example, \autoref{lst:link} shows a SPARQL query for retrieving a given part-of-speech tag of the English idiom \emph{``out of the blue"} from the same resource exists in \emph{DBnary}.

\begin{lstlisting}[label=lst:link, float=htb, style=sparql, numbers=left, numberstyle=\tiny, 
caption=Retrieving data from different resources.]
SELECT ?pos
    WHERE { 
      ?idiom rdfs:label "out of the blue"@en;
               owl:sameAs ?ext_idiom.
      SERVICE <http://kaiko.getalp.org/sparql> {
        SELECT ?ext_idiom ?pos
        WHERE{
          ?ext_idiom dbnary:partOfSpeech ?pos
        }
    }
}
\end{lstlisting}