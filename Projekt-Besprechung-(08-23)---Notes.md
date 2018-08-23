# Notes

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

- `(anfang W4) 15.Sept zwischentermin ausmachen`

- Zeit
	- 6 wochen laut LP
	- 4-5 eher realistisch
	- doch 6 wochen, --> 27.08. (W1) - 05.10. (W5)

# Fixe Sachen 

Von uns selbst bestimmt :)

- Python
- "Conversational AI for Mensa food recommendations"


## For propositionm of concrete topics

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

- Arbeitsplan:
	- W1 Scraping, data preparation + normalization
	- W2+3 Clustering, Ident. representative sample points + similarity function
	- W4 Conversations
	- W5 Anbindung an Channels
	- W6 Evaluation (Case Study)

--> email an Joachim Folz~
	- im Bilde ist und sich mitgenommen fühlt