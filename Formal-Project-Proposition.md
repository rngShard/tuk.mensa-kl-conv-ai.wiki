# Project: "Conversational AI for Mensa food recommendations"

Given data on the [current menus](mensa-kl.de) in TUK's mensa as well as a historical rating data in the form of a user-menu-rating matrix, this project's goal is to implement a **Conversational AI Recommender System** displaying the current menu options to the user by learning his preferences.

This will be done by implementing a _similarity function_ comparing a user to generated user profiles based on past food ratings. Different _similarity functions_ will be evaluated. Additionally, _clustering_ will be applied on user data to find profiles and preferences that separate the corpus of users into selected groups which could then be employed as named reference entities. This could also employ _Decision Trees_ or _PCA_ to position selected profiles on a plane to visually assess the separation quality.
Based on the above depicted background knowledge, the recommender system would identify a user's preferences by e.g. asking a _set of specific questions_ that well separate the spectrum of found groupings and propose menus from the available offerings of [Mensa-KL](mensa-kl.de). 

The system interface exposed to the user - being a speech- or text-based channel of choice (Google Assistant / Telegram / Facebook Messenger / ...) - needs to connect to a conversational interface of a _Natural Language Understanding (NLU)_ component. The NLU component then employs intent classification & named entity recognition as would be done by OpenSource solutions like [RasaNLU](https://github.com/RasaHQ/rasa_nlu). Consecutively, having profiled the user, the menu recommendation follows.

Properly utilizing and connecting the NLU component will be mostly manual labor. Weighting ratings and accounting for missing entries will involve assuming certain _hypotheses_ on the training data.
To assess recommendation quality and possible (re-)validate hypotheses, a _user study_ will be conducted to be delivered alongside the final developed application.

# Schedule

*Time scope*: starting on **August 27th** and ending on **October 5th** (6 weeks in total)

| Week  | Work to be done |
| :---: | --- |
| W1    | Scraping, data preparation + normalization |
| W2+3  | Clustering, Ident. representative sample points + similarity function |
| W4    | Conversations |
| W5    | Connect to Channels (text/speech-based: Google Assistant, Telgram, ...) |
| W6    | Evaluation (Case Study) |