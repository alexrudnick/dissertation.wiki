  * introduction, overview
    * background for the problem
    * why CL-WSD matters
    * some good lexical choice examples
    * thesis statement: CL-WSD is a feasible and practical means for lexical selection in a hybrid MT system for a language pair with relatively modest resources.
    * Intuition: when translating into a lower-resourced language, our target-language LM cannot do as much work in lexical selection for us, so we need to do more work understanding the source-language text. Hence. WSD.
    * We'll demonstrate this with a number of CL-WSD experiments (showing we can do it), and integrate CL-WSD into a number of MT systems (to show that it helps).
    * research questions
      * Can we use monolingual evidence from the source language to help with CL-WSD?
      * Can we use multilingual evidence from the source language with _other_ languages?
      * Can we use sequence labeling techniques?
      * Which kinds of MT systems can benefit from CL-WSD?
    * structure of the rest of the dissertation
       * here's what happens in the subsequent chapters
  * background
    * history of CL-WSD
    * Guarani language
    * maybe Quechua and Amharic languages too!
  * related work
      * CL-WSD approaches in vitro
      * WSD with sequence models
      * lexical selection in RBMT
      * CL-WSD for SMT
      * WSD for lower-resourced languages
      * SemEval and Senseval
      * Translation into MRLs
  * overview of tasks and evaluation
    * using the Bible: how why
      * background on using Bible as corpus ...
    * using Europarl for multilingual evidence
    * evaluation (although maybe distribute this into the other chapters)
    * training and test sets that we'll use
    * why these are sensible
    * something Zipfian about most common words being most polysemous.
      * Test set on 100 most common words.
      * test set on Bible sentences: sample a bunch of sentences that use those 100 most common words
  * learning from monolingual data
    * unsupervised learning from big corpora
    * extracting features with existing NLP tools
    * CL-WSD experiments
    * don't get too carried away -- but use word2vec and brown clusters
  * learning from multilingual data
    * europarl
    * prepackaged multilingual data: the PPDB
    * other bitext for Spanish
    * joint classification with MRFs
    * classifier stacking
    * CL-WSD experiments
  * sequence models
    * MEMMs
    * linear chain CRFs (maybe)
    * CL-WSD experiments
  * all together now: combining different signals
    * CL-WSD experiments
  * integration into MT systems
    * SQUOIA
    * Terere: hybrid MT with cdec for es-gn
      * language models for Guarani
      * CL-WSD at runtime with cdec in Python
      * getting morphology right
      * important: don't spend too much time on this, like comparing different SMT styles
      * training by symmetrization to extract phrases: that's our training set for CL-PSD
        * maybe this is really important for es-gn -- Spanish phrases often translate to Guarani words.
    * (future work for somebody) Hiitktuu: Mike's new MT system; can we do CL-WSD for that too?
    * MT experiments
  * conclusions
    * we can do it
    * it works well
    * nobody had investigated these particular strategies before: now we can make better word choices when translating from a resource-rich language to a resource-poor one