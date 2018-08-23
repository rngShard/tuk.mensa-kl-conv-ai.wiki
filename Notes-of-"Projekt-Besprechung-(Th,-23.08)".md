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


# Formal proposition

**Title**: "_Conversational AI for Mensa food recommendations_"

Given data on the [current menus](mensa-kl.de) in TUK's mensa as well as a historical rating data in the form of a user-menu-rating matrix, this project's goal is to implement a **Conversational AI Recommender System** displaying the current menu options to the user by learning his preferences.

This will be done by implementing a _similarity function_ comparing a user to generated user profiles based on past food ratings. Additionally, _clustering_ will be applied on user data to find profiles and preferences that separate the corpus of users into selected groups which could then be employed as named reference entities. This could also employ _Decision Trees_ or _PCA_ to position selected profiles on a plane to visually assess the separation quality.
Based on the above depicted background knowledge, the recommender system would identify a user's preferences by e.g. asking a _set of specific questions_ that well separate the spectrum of found groupings and propose menus from the available offerings of [Mensa-KL](mensa-kl.de). 

Die system interface exposed to the user - being a speech- or text-based channel of choice (Google Assistant / Telegram / Facebook Messenger / ...) - needs to connect to a conversational interface of a _Natural Language Understanding (NLU)_ component. The NLU component then employs intent classification & named entity recognition as would be done by OpenSource solutions like [RasaNLU](https://github.com/RasaHQ/rasa_nlu). Consecutively, having profiled the user, the menu recommendation follows.

Properly utilizing and connecting the NLU component will be mostly manual labor. Weighting ratings and accounting for missing entries will involve assuming certain _hypotheses_ on the training data.
To assess recommendation quality and possible (re-)validate hypotheses, a _user study_ will be conducted to be delivered alongside final developed application.

## In Bulletpoints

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

## Schedule

*Time scope*: starting on **August 27th** and ending on **October 5th** (6 weeks in total)

| Week  | Work to be done |
| :---: | --- |
| W1    | Scraping, data preparation + normalization |
| W2+3  | Clustering, Ident. representative sample points + similarity function |
| W4    | Conversations |
| W5    | Connect to Channels (text/speech-based: Google Assistant, Telgram, ...) |
| W6    | Evaluation (Case Study) |


# Decisions, ToDos etc.

- use *Python* (ToDo: 2 or 3?)
- ToDo: email _Formal Proposition_ & _Schedule_ information to [Joachim Folz](mailto:joachim.folz@dfki.uni-kl.de) 
- (W4) within week of September 15th (Darko back from vacation) meeting with Darko