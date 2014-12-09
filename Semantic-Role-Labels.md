### Guidelines for Semantic Role Labels
Semantic roles includes 8 different tags: 

* BNF - Benefactive
* DIR - Direction
* EXT - Extent
* LOC - Locative
* MNR - Manner
* PRP - Purpose or reason
* TMP - Temporal
* VOC - Vocative

***

**AM-BNF**

1. With the DEP label of PRP, NN, NNS, NNP, NNPS (ie. him, people, Henry)
       - Declare as an instance for the node.
       - It is the direct object receiving the action of the sentence.
2. With the DEP label of IN (ie. for, to)
       - Declare as an attribute for the node, including all subtree nodes(phrases).
       - It modifies the PRP, NN, NNS, NNP, NNPS before and indicates direction (Giver -> Receiver).

***

**AM-DIR**

1. With ALL DEP labels
       - Declare as an attribute for the node, including all subtree nodes(phrases).
       - It modifies the VB(its parent for mot of the time) before.

***

**AM-EXT**

1. With the DEP label of RB, JJ
       - Declare as an attribute for the node. The node should have no children(If it does, it should be the next category).
       - It modifies the VB(its parent for mot of the time) before.
2. With the DEP label of IN, TO, RBR, RBS, JJR, JJS
       - Declare as an attribute for the node, including all subtree nodes(phrases).
       - It modifies the VB(its parent for mot of the time) before.

Exception:
- Units: Should not have the SRL of AM-EXT (Simply an attribute modifying a noun)
- '%' sign: Should not have the SRL of AM-EXT (Simply an attribute modifying a noun)

***

**AM-LOC**

1. With DEP label of NN, NNS, NNP, NNPS
        Declare as an attribute for the node. The node should have no children(If it does, it should be the next category).
       - It modifies the NN, NNS, NNP, NNPS(its parent for mot of the time) before.
2. With DEP label of IN, WRB
       - Declare as an attribute for the node, including all subtree nodes(phrases).
       - It modifies the VB(its parent for mot of the time) before.

***