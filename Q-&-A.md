##### Glue Grammars (Jonny)
* Two glue grammars are created for each non-terminal: S --> (X, X) and S --> (S X, S X)
* More informaiton at git@github.com:jweese/thrax.wiki.git

##### Grammar Extraction Orders (Jonny)
* In the order that is according to left hand of the rules:

    1. constituent, e.g. NN, JJ
    1. concat, e.g. A + B  (double concat A+B+C is too costly in decoding)
    1. CCG, e.g. A/B or A\B
    1. X  (given different circumstances, see Jonny's github check-in notes, reverse engineered from SAMT)

* In the decoding process, these grammars are treated equally and only differ by the features, e.g. ContainX= 0 or 1. And once X is involved, all its parent nodes will only possibly be X.

##### MERT vs. PRO
* MERT is good for < 15 features; PRO is faster for a lot of features.

* More about PRO, refer to the paper "Tuning as Ranking" written by Mark Hopkins and Jonathan May

##### Decoding Space N?-best
* default 300 is generally large enough to have some reasonable outputs

* have to provide tuning data in order to make a reasonable model

##### Features (Juri, Jonny, Matt ...)
* Component Features
   tm_glue_0 is an indicator for the glue grammar (which contains rules like S -> S NP, and allows the decoder to just concatenate subtrees). Joshua generates prefixes for feature names: "tm_" + grammar name + "_" + feature name/index. So, tm_glue_0 refers to the first feature in the glue grammar (which is always 1 by default). This allows the decoder to learn a penalty (or preference) for using glue rules over "proper" SCFG derivations.

* WordPenalty see section about "Identity Rules"

* Rule-level Features

##### 'Owner' of the rule

* OWNER is the "owner" of the rules in the grammar; this is used todetermine which set of phrasal features apply to the grammar's rules.  Having different owners allows different features to be applied to different grammars, and for grammars to share features across files.

* Explained more in details in the joshua.config file.

##### Deletion Rules (?)

"Basically, I generated a list of adjectives etc. from the grammar I was using, and added a new rule for each that allowed for the deletion. Generally, you can take the lexical part of PPDB XL (which is what you are using, I think), grep for [RB] and [JJ] and create a new grammar with deletion rules and some deletion indicator feature. Joshua can handle multiple grammars (via the "tm" line in the config file)." - Juri

##### Identity Rules (?)
* handled in Joshua decoder, it implicitly creates identity rules for OOV or every word like OOV --> (tok, tok). There is a flag called true_oovs_only in the pipeline (defined in ./src/joshua/decoder/chart_parser/Chart.java), but with empty rule features. 

"In the chart, we add an OOV rule for every token in the input sentence. The rule is initialized with "" as the sparse feature string." - Jonny

"There is a feature that is triggered each time one is used, called OOVPenalty, so that is tunable. The OOVPenaltyFF feature (when activated with a line feature_function = OOVPenalty) will look at every rule used, and, if the rule's owner is "oov", will fire the feature. This is sort of a hack. As you suggest, and to be consistent, a better way to do it would be to have a feature named tm_oov_0 and a single value of "-1" in the sparse_features value when we initialize these OOV rules (which are already placed in their own grammar, created on-the-fly for each sentence, owned by "oov")." - Matt

"WordPenalty is a feature that assigns a cost to each word generated. OOVPenalty assigns a cost to OOVRules, which are identity rules that the decoder generates for every input word in case it's not part of its known vocabulary. " - Juri

##### Re-ranking (? Courtney, Juri, Matt, Jonny ...)
* Default in the pipeline
pipeline.pl search 'rerank' will show two options, but it only re-ranks using rule-level features plus LM features etc.

* How to add sentence-level features for re-ranking? 



