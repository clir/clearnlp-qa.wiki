**A0 label** 

A0 label in most cases appear as an AGENT as a relation to the predicate. Examples:

sell-v -> _seller_  
buy-v  -> _buyer_  
give-v -> _giver_

In this case, **one (possibly two)** instances will be created.

1. Instance of an AGENT label, that will have a link to the predicate in _m\_predicate_ map, and
2. (if needed) Instance of a predicate label (if has not been created before) that will have a link to the AGENT label in the _m\_arguments_ map.

Also, based on the POS tag, appropriate attributes if necessary will be added to the _m\_attrbutes_ Map in the AGENT instance.