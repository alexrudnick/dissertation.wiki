  * introduction
    * background for the problem
    * history of CL-WSD
    * Guarani language
    * maybe Quechua and Amharic languages too!
  * evaluation
    * training and test sets that we'll use
    * why these are sensible
  * learning from monolingual data
    * unsupervised learning from big corpora
    * extracting features with existing NLP tools
    * CL-WSD experiments
  * learning from multilingual data
    * europarl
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
    * MT experiments
  * conclusions
    * we can do it
    * it works well
    * nobody had investigated these particular strategies before: now we can make better word choices when translating from a resource-rich language to a resource-poor one