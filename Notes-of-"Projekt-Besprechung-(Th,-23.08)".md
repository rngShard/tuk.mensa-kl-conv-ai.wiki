- recommender system with new type of data (no "copy music-data demo")
- existing rating data --> clustering
    - "Schaar der mensa besucher in gruppen einteilen"
    - num. of clusters / cluster labels (type of food?)
- proceed with conversational AI
    - not only reading what's all the menus today
    - recommend, possibly 1 or 2 questions; "short dialogue"
        - RasaNLU for dialogue
	    - rasa: Input von Joachim Pfolz~ (-> nah an die algorithmen)
	    - Alexa analytics, Google Dialog Flow etc. is mostly front-end (--> algorithms/procedures!?)
	    - question of how to properly connect Rasa to input platform ("Fleisarbeit")
        - --> then similarity computation / clustering / ... #NiceStuff
	- MIT + scikit learn
- platform conversational: not necessarily Alexa / FB-messenger as initially proposed (free choice!)
- Main goal: know how all AI specific procedures work
    - implement ourselves where needed
    - allowed to use frameworks (SciKit Learn, ...) as long as employed algorithms are basic and fully understood (e.g. k-Means, SVM, Linear Regression, ...)
    - e.g. Rasa: "ist näher zum back-end, daher nice"


# Formal Project Proposition (bulletpoints)

For formulated text (+ schedule), see this [wiki page](https://github.com/rngShard/tuk.mensa-kl-conv-ai/wiki/Formal-Project-Proposition).

- **Title**: "_Conversational AI for Mensa food recommendations_"
- given data on current food menus
- given "bewertungsmatrix" based on historical data
- -> similarity functions
- clustering, cluster labeln (grouping, naming)
- interfaces through interface NLU componente (intent classification, named entity recognittion) based on [RasaNLU](https://github.com/RasaHQ/rasa_nlu) / other ML libraries
- user-classification in dialogue (assign into clusters upon engaging the recommender service)
    - Decision Trees / PCA (/t-SNE?) after clustering to find which samples best separate the clusters
	- position user in cluster space
	- ?? break down menus into features / semantic concepts (probably to much work)
- NLU components
- problem of "missing (sparse) ratings"
    - -> assume hypothesis
- (end1) prototype app (speech- / text-based on any channel (e.g. Google Assistent, Telegram, ...))
- (end2) Case Study
	- test Web-App
	- test Hypotheses


# Decisions, ToDos etc.

- use *Python* (ToDo: 2 or 3?)
- ToDo: email _Formal Proposition_ & _Schedule_ information to [Joachim Folz](mailto:joachim.folz@dfki.uni-kl.de) 
- (W4) within week of September 15th (Darko back from vacation) meeting with Darko