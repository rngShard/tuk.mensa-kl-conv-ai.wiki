- recommender mit neuen (kein eifaches copy)
- bstehende bewertungs daten --> clustering
	- "schaar der mensa besucher in gruppen einteilen"
	- clustering groessen
	- labeling der gruppen (->essen?)

- dann conversational:
	- nicht nur vorlesenwas es heute gibt
	- empfelhung, ggf noch 1 2 fragen
	- "kurzer dialog"
	- rasa fuer dialog
		- rasa: Input von Joachim Pfolz~ (-> nah an die algorithmen)
		- alexa patform, google dialog flow etc ist mehr frontend (--> Verfahren!!!)
		-/ microsoft bot tool (forwarding), --> viele projecte wie connecten (fertiges Rasa an platform, ...)
	- MIT + scikit learn
	- anbindung an text system dann fleissarbeit
		- aehnlichkeit / clustering / ... NICE :)

- platform conversational: nicht zwingend alexa / fb messener
	- kann auch telgram sein oso

- Ziel ist alles von KI selbst zu sehen wie's klappt (selbst implementieren ggf);
- Drum herum kann fertiges aber genutzt werden (spannend ist eher algo) (e.g. rasa ist backend naeher, daher nice)
- Clustering, CV, ... (basics) auch skikit learn nutzen oso



# Formal proposition
Project-title: "_Conversational AI for Mensa food recommendations_"

- gibt datenbestand der aktuellen essen
- bewertungsmatrix auf basis historischer daten
--> similarity functions
- clustering
- cluster labeln (grouping, naming)
- with that backgorund knoiwledge built recmmendationsystem
- schnittstelle durch conversational interface nlku componente (intent classification, named entity recognittion) auf basis von rasa / ML libraries
- im dialog eine nutzerklassifikation (einteilung in cluster bei anfrage)
	- ? entscheidungsbaum / pca nach clustering rausfinden welche datenpunkte die cluster am besten trennen (welche samples am besten trennen der cluster)
	- position user in cluster space
	- ?? essen in feature runterbrechen (sematische conzepte)
- NLU componente
- problem "nicht vorhandene bewertungen"
	- -> ueber hypothese
- (end1) prototypische anwendung (sprach/text basierter kanal (e.g. google assistent, telgram, ...))
- (end2) case study
	- test webapp
	- testen der hypothesen

## Schedule

*Time scope*: starting on **August 27th** and ending on **October 5th** (6 weeks in total)

| Week  | Work to be done |
| :---: | --- |
| W1    | Scraping, data preparation + normalization |
| W2+3  | Clustering, Ident. representative sample points + similarity function |
| W4    | Conversations |
| W5    | Connect to Channels (text/speech-based: Google Assistant, Telgram, ...) |
| W6    | Evaluation (Case Study) |


# Decisions

- use *Python* (ToDo: 2 or 3?)
- ToDo: email _Formal Proposition_ & _Schedule_ information to [Joachim Folz](mailto:joachim.folz@dfki.uni-kl.de) 
- (W4) within week of September 15th (Darko back from vacation) meeting with Darko