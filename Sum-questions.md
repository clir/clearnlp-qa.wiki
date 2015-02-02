Current statistics: 

Parsed questions: **157**  
Correctly answered questions: **43**  
Incorrectly answered questions: **114**  

Accuracy: **43/114 = 37% of sum questions**


Identified problems in parsing/solving these questions:  
* Difference with _go_ verb (A1/A4 labels). Must perform searching in right subtree for container. Examples: arith-qs.ah, arith-qs.bj.cnlp, arith-qs.bt. This problem concern **6 questions**
* Verbs that change possession (either + or -), (e.g.: _Tim placed 3 pencils in the drawer_). Must recognize these verbs somehow. Examples: arith-qs.an. This problem concern **17 questions**
* Dependency parsing errors:
* * adsad