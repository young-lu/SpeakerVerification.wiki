# Voice Authentication

* the identification of a specific person through voice biometrics

* NOT speaker identification

* voice authentication is a pattern recognition problem

* many different methods used to recognize patterns

** neural networks seem state of the art

** convert recorded acoustic to waveform graph from which voice biometrics are determined and compared to those of enrolled user

* most commercial systems rely on the user to know a password AND repeat a newly generated phrase


## Hey Siri

* always turned on, constantly listening for the phrase "Hey Siri"

* detector always listening, breaks constant stream of audio into 16,000 waveform graph samples per second

* deep neural networks used to convert the pattern into a confidence (probability) distribution over at least 20 different classes of sounds

** a voice biometric signatures created by a deep neural network is called a "d-vector"; apparently improved from "i-vectors"

* 2 pass system: the DNN process is "woken up" when the score for a segment of audio (the probability that it's part of "Hey Siri") is high enough; this means a less powerful neural network is used to provide this score most of the time

* algorithms were taught using hours of audio (arbitrary recording, such as podcasts) testing 


## Okay Google

* very similar to Hey Siri's scheme

* Listen, Attend, Spell architecture

* Google makes the point that the learning algorithm is "end-to-end"; the Listening, Attending, and Spelling are learned simultaneously 

* trained with acoustic files and corresponding text; no manually input lexicon or text normalization

* as of December 2017 Okay Google cannot learn the correct spellings of rarely used words such as proper nouns


***
https://en.wikipedia.org/wiki/Google_Now#References
https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/41939.pdf
https://arxiv.org/pdf/1505.06427.pdf
https://machinelearning.apple.com/2017/10/01/hey-siri.html