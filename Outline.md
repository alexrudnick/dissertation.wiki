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
  * background
    * history of CL-WSD
    * related work
    * Guarani language
    * maybe Quechua and Amharic languages too!
  * evaluation (although maybe distribute this into the other chapters)
    * training and test sets that we'll use
    * why these are sensible
  * learning from monolingual data
    * unsupervised learning from big corpora
    * extracting features with existing NLP tools
    * CL-WSD experiments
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
    * Hiitktuu: Mike's new MT system; can we do CL-WSD for that too?
    * MT experiments
  * conclusions
    * we can do it
    * it works well
    * nobody had investigated these particular strategies before: now we can make better word choices when translating from a resource-rich language to a resource-poor one
