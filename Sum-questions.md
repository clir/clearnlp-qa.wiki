Current statistics: 

Parsed questions: **157**  
Correctly answered questions: **43**  
Incorrectly answered questions: **114**  

Accuracy: **43/114 = 37% of sum questions**


Identified problems in parsing/solving these questions:  
* ~~Difference with _go_ verb (A1/A4 labels). Must perform searching in right subtree for container. Examples: arith-qs.ah, arith-qs.bj.cnlp, arith-qs.bt. This problem concern **6 questions**~~
* Verbs that change possession (either + or -), (e.g.: _Tim placed 3 pencils in the drawer_). Must recognize these verbs somehow. Examples: arith-qs.an. This problem concern **17 questions**
* Dependency parsing errors:
  * _grow_ verb is parsed incorrectly (arith-qs.ap). This problem concern **19 questions**
  * _served_ verb is parsed incorrectly (is serve.01, should be serve.02, e.g.: arith-qs.av). This problem concern **4 problems**
  * Mix of parameteres in container (e.g.: Jason has 43 blue and 16 red marbles, arith-qs.az), A1 is blue, should be marbles. This problem concern 1 + 
  * Unidentified problem (arith-qs.ij.cnlp)
* Synonyms (bought, spend). (e.g.: arith-qs.eu) Problem concern 1 + 1 + 1 + 1 + 1
* Co-reference. Problem concern 1 + 1
* _and_ as connection between two states (for example: Alyssa paid $ 12.08 for grapes , and $ 9.85 for cherries). Problem concern **unknown (probably > 25-30)** questions (also arith-qs.fq.cnlp, arith-qs.ig)
* Predicate is not recognized in question (e.g.: A car company produced 3884 cars in North America and 2871 cars in Europe . How many cars is that in all ? arith-qs.fi). Problem concern 1  
* This has not been recognized, but has to be implemented: attributes of containers  

Unidentified errors:
* _Sara got fast food for lunch . Sara spent $ 5.36 on a hotdog and $ 5.10 on a salad . What was the total of the lunch bill ?_ (arith-qs.ew) (parsing amounts + and, second sum is not connect with semantic labels.   
* Before December , customers buy 1346 ear muffs from the mall . During December , they buy 6444 , and there are none . In all , how many ear muffs do the customers buy ? (6444 is not associated with any noun)  
* An oil pipe in the sea broke . Before engineers started to fix the pipe , 2475 gallons of oil leaked into the water . A total of 6206 gallons of oil leaked before the pipe was fixed . How many gallons of oil leaked while the engineers were fixing the pipe ? (no idea why is not working)  
* Karen added 0.25 cup of walnuts to a batch of trail mix . Later , she added 0.25 cup of almonds . How many cups of nuts did Karen put in the trail mix in all ?  
* Elizabeth went to the salon and had 0.375 inch of hair cut off . The next day she went back and asked for another 0.5 inch to be cut off . How much hair did she have cut off in all ?   
* A spaceship traveled 0.5 light-year from Earth to Planet X and 0.1 light-year from Planet X to Planet Y. Then it traveled 0.1 light-year from Planet Y back to Earth . How many light-years did the spaceship travel in all ? (but probably it's missing _and_)  
* A renovation project required 0.16666666666666666 truck-load of sand , 0.3333333333333333 truck-load of dirt , and 0.16666666666666666 truck-load of cement . How many truck-loads of material were needed in all ? (parsing error, so not only and)  
* Karin 's science class weighed plastic rings for an experiment . They found that the orange ring weighed 0.08333333333333333 ounce , the purple ring weighed 0.3333333333333333 ounce , and the white ring weighed 0.4166666666666667 ounce . What was the total weight of the plastic rings ?  
* Roadster 's Paving Company used 10 tons of cement to pave Lexi 's street and 5.1 tons of cement to pave Tess 's street . How much cement did Roadster 's Paving Company use in all ?   
* A bucket contains 3 gallons of water . If Derek adds 6.8 gallons more , how many gallons will there be in all ? 
* At a pizza party , Mason and his friends drank 2.6666666666666665 bottles of lemon-lime soda and 2.6666666666666665 bottles of cola . How much soda did they drink in all ?  
* As part of a lesson on earthquakes , a science class is researching the movement of a nearby fault line . The fault line moved 1.25 inches during the past year and 5.25 inches the year before . How far did the fault line move in all ? 
* Terrell hiked 8.2 miles on Saturday . Then , on Sunday , he hiked another 1.6 miles . How far did Terrell hike all together ?  
* Marta picked 2 pumpkins . The first pumpkin weighed 4 pounds , and the second pumpkin weighed 8.7 pounds . How much did the 2 pumpkins weigh all together ? (parsing question error)  
* There were a total of 8 football games this year , 4 are played at night . Keith missed 4 of the games . How many football games did Keith go to in total ?   
* Mary went to the mall . She spent $ 13.04 on a shirt and $ 12.27 on a jacket . She went to 2 shops . In total , how much money did Mary spend on clothing ? (parsing question error)  
* Tom bought a skateboard for $ 9.46 , and spent $ 9.56 on marbles . Tom also spent $ 14.50 on shorts . In total , how much did Tom spend on toys ? (parsing question error)  
* Mary got fast food for lunch . Mary spent $ 1.08 on soup and $ 4.80 on a salad . Mary paid with a 20 dollar bill . What was the total of the lunch bill ?  
* For his car , Mike spent $ 118.54 on speakers and $ 106.33 on new tires . Mike wanted 3 CD 's for $ 4.58 but decided not to . In total , how much did Mike spend on car parts ?  (parsing question error)  
* Joan spent $ 15 on shorts and $ 14.82 on a jacket , and $ 12.51 on a shirt . She went to 3 shops . In total , how much money did Joan spend on clothing ?  (parsing question error)  
* Alyssa went to 11 soccer games this year , but missed 12 . She went to 13 games last year and plans to go to 15 games next year . How many soccer games will Alyssa go to in all ? (parsing question error)  
* 


Well-known problems:

* There were a total of 8 football games this year , 4 are played at night . Keith missed 4 of the games . How many football games did Keith go to in total ? - Here, total was taken as A1. It would be useful to perform search in subtree for any noun that has a dependent of num and that would be a state.