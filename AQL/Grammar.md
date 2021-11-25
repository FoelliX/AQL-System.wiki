# AQL-Question Grammar
The grammar on this page was **not updated after version 1.2.0**.  
The up-to-date grammar can be found in the JavaCC grammar file: [QuestionGrammar.jj](https://github.com/FoelliX/AQL-System/blob/master/src/de/foellix/aql/datastructure/handler/QuestionGrammar.jj)

---

||||
|-|-|-|
|G|=|(T, N, P, S)|

## (Non-)Terminals & Startsymbol
||||
|-|-|-|
|T<sub>FromTo|=|{`"Flows"`}|
|T<sub>In</sub>|=|{`"Permissions"`, `"IntentSources"`, `"IntentSinks"`, `"IntentFilters"`, `"Intents"`}|
|T<sub>op1</sub>|=|{ `"UNIFY"`, `"CONNECT"` }|
|T<sub>op2</sub>|=|{ `"FILTER"` }|
|T|=|T<sub>FromTo</sub> &cup; T<sub>In</sub> &cup; T<sub>op1</sub> &cup; T<sub>op2</sub> &cup; <br>{`"?"`, `"!"`, `"'"`, `"FROM"`, `"TO"`, `"IN"`, `"FEATURING"`, `"USES"`, `"->"`, `"("`, `")"`, `"["`, `"]"`, "&#x2223;", `"="`, `"Statement"`, `"Method"`, `"Class"`, `"App"`} &cup;  <br>{w &#x2223; w = ( any symbol except " ' ")<sup>+</sup> }|
|N|=|{&#10092;answer&#10093;,&#10092;element&#10093;, &#10092;features&#10093;, &#10092;feature&#10093;, &#10092;fromTo&#10093;, &#10092;in&#10093;, &#10092;operator&#10093;, &#10092;operators1&#10093;, &#10092;operators2&#10093;, &#10092;query&#10093;, &#10092;question&#10093;, &#10092;reference&#10093;, &#10092;string&#10093;, &#10092;soi&#10093;, &#10092;soiFromTo&#10093;, &#10092;soiIn&#10093;, &#10092;uses&#10093;, &#10092;use&#10093;}|

||||
|-|-|-|
|S|=|&#10092;query&#10093;|

## Production Rules

||||||
|-|-|-|-|-|
|P|=|{|||
||p1:|&#10092;query&#10093;|::=|&#10092;element&#10093;<sup>+</sup> ,|
||p2:|&#10092;element&#10093;|::=|&#10092;question&#10093; (`"FEATURING"` &#10092;features&#10093;)<sup>?</sup> (`"USES"` &#10092;uses&#10093;)<sup>?</sup> `"?"` &#x2223; &#10092;answer&#10093; `"!"` &#x2223; &#10092;operator&#10093;,|
||p3:|&#10092;question&#10093;|::=|(&#10092;soiFromTo&#10093; (&#10092;fromTo&#10093; &#x2223; &#10092;in&#10093;)) <br> &#x2223; (&#10092;soIn&#10093; &#10092;in&#10093;),|
||p4:|&#10092;features&#10093;|::=|&#10092;feature&#10093; (`","` &#10092;feature&#10093;)*,|
||p5:|&#10092;feature&#10093;|::=|&#10092;string&#10093;,|
||p6:|&#10092;uses&#10093;|::=|&#10092;use&#10093; (`","` &#10092;use&#10093;)*,|
||p7:|&#10092;use&#10093;|::=|&#10092;string&#10093;,|
||p8:|&#10092;answer&#10093;|::=|&#10092;string&#10093;,|
||p9:|&#10092;operator&#10093;|::=|(&#10092;operators1&#10093; `"["` &#10092;element&#10093; (`","`&#10092;element&#10093;)* `"]"`) <br>&#x2223; (&#10092;operators2&#10093; `"["`  &#10092;element&#10093; <br>&nbsp;&nbsp;&nbsp; ("&#x2223;" &#10092;string&#10093;  `"="`  &#10092;string&#10093;)<sup>?</sup><br>&nbsp;&nbsp;&nbsp; ("&#x2223;" &#10092;soi&#10093;)<sup>?</sup><br>`"]"`),
||p10:|&#10092;fromTo&#10093;|::=|`"FROM"` &#10092;reference&#10093; `"TO"` &#10092;reference&#10093;,|
||p11:|&#10092;in&#10093;|::=|`"IN"` &#10092;reference&#10093;,|
||p12:|&#10092;reference&#10093;|::=|<br>(`"Statement"` `"("` &#10092;string&#10093; `")"` `"->"`)<sup>?</sup> <br> (`"Method"` `"("` &#10092;string&#10093; `")"` `"->"`)<sup>?</sup><br>(`"Class"` `"("` &#10092;string&#10093; `")"` `"->"`)<sup>?</sup><br>(`"App"` `"("` &#10092;string&#10093; ("&#x2223;" &#10092;string&#10093;)<sup>?</sup> `")"`,|
||p13:|&#10092;operators1&#10093;|::=|{w &#x2223; w &isin; T<sub>op1</sub> },|
||p14:|&#10092;operators2&#10093;|::=|{w &#x2223; w &isin; T<sub>op2</sub> },|
||p15:|&#10092;soi&#10093;|::=|&#10092;soiFromTo&#10093; &#x2223; &#10092;soiIn&#10093;,|
||p16:|&#10092;soiFromTo&#10093;|::=|{w &#x2223; w &isin; T<sub>FromTo</sub> },|
||p17:|&#10092;soiIn&#10093;|::=|{w &#x2223; w &isin; T<sub>In</sub> },|
||p18:|&#10092;string&#10093;|::=|`"'"` ( any symbol except `"'"`)<sup>+</sup> `"'"`|
|||}||||



