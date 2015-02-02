Current statistics: 

Parsed questions: **157**  
Correctly answered questions: **43**  
Incorrectly answered questions: **114**  

Accuracy: **43/114 = 37% of sum questions**


Identified problems in parsing/solving these questions:  
* Difference with _go_ verb (A1/A4 labels). Must perform searching in right subtree for container. Examples: arith-qs.ah, arith-qs.bj.cnlp, arith-qs.bt. This problem concern **6 questions**
* Verbs that change possession (either + or -), (e.g.: _Tim placed 3 pencils in the drawer_). Must recognize these verbs somehow. Examples: arith-qs.an. This problem concern **17 questions**
* Dependency parsing errors:
  * _grow_ verb is parsed incorrectly (arith-qs.ap). This problem concern **19 questions**
  * _served_ verb is parsed incorrectly (is serve.01, should be serve.02, e.g.: arith-qs.av). This problem concern **4 problems**
  * Mix of parameteres in container (e.g.: Jason has 43 blue and 16 red marbles, arith-qs.az), A1 is blue, should be marbles. This problem concern 1 + 
* Synonyms (bought, spend). (e.g.: arith-qs.eu) Problem concern 1 + 1
* 

Unidentified errors:
_Sara got fast food for lunch . Sara spent $ 5.36 on a hotdog and $ 5.10 on a salad . What was the total of the lunch bill ?_ (arith-qs.ew) (parsing amounts + and, second sum is not connect with semantic labels(