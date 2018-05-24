# Task description
## Commonsense machine comprehension
Machine comprehension is the task of deciding which answer is correct for a question given a passage and doing all this with computers. Commonsense in this context means that a question may not be directly linked to the passage, but anyone would know the answer to it by common sense.
## My Task
My task for the semester was to understand the commonsense-rc (see below) system and add new features to it, to try to improve the results. For this purpose I've learned about 4lang representations of linguistic units and used it to integrate the new features into the system.
# Commonsense-rc
The commonsense-rc is the system developed by Liang Wang for the https://competitions.codalab.org/competitions/17184 competition. The system had 83.95% max dev accuracy with extra pretraining and 82.6364% without that.
The system expects preprocessed data as its input. These data are:
* conceptnet relations between the words of the passage and the words of the question and also the words of the passage and the words of the answer/choice
* part-of-speech tags of the words of the passage and the words of the question
* named-entity recognition tags of the words of the passage
* word-level embedding
The system is a neural network that consist of multiple layers.
![Commonsense-rc](https://github.com/intfloat/commonsense-rc/blob/master/image/TriAN.jpg)

First there are embedding layers for the pos, ner, rel and word embeddings. The output of the word go into so called sequence attention layers in pairs. Then the pos, ner, rel and sequence attention outputs go in selectively three RNN layers which go into self attention. The output of the network is the truthfulness of the answer.
# 4lang
4lang representation of any linguistic unit is a graph constructed from the dictionary definition of the word(s) and the relationship between the words.
There is a rest-api service that helped me with the graph construction. The endpoints I used are the following:
* http://hlt.bme.hu/4lang/definition - for the word definitions
* http://hlt.bme.hu/4lang/default
* http://hlt.bme.hu/4lang/expand
* http://hlt.bme.hu/4lang/abstract
# My work
I studied the commonsense-rc system and added new features to it. Namely I integrated asymmetric word-level 4lang similarities and asymmetric passage-level 4lang similarities.
The passage-level 4lang similarities are calculated using the edge overlaps. The original method can be found here: https://github.com/recski/semantic_parsing_szte_bme/blob/master/nli_baselines/Adam/utils.py
For the word-level 4lang similarities I modified the method to account for not just the edge but the vertex matches as well.

**Results with the default endpoint**
* With the conceptnet: 82.9908%
* Without the conceptnet: 82.849%

**Results with the expand endpoint**
* With the conceptnet: 83.2034%
* Without the conceptnet: 82.8490%

**Results with the abstract endpoint**
* With the conceptnet: 82.8490%
* Without the conceptnet: 82.3529%