## Proces
### Obstakels / uitdagingen
#### UI en of Webhooks

Bij Google Voice Assistant kun je een project / action aanmaken. Binnen die actions kun je intents aanmaken. Een intent kun je eigenlijk zien als een actie die iets uitvoert op het moment dat er iets specifieks gezegd wordt of als er iets gezegd wordt wat Google herkent d.m.v. training phrases die jij handmatig toe kunt voegen.

Trainingphrases zijn bepaalde zinnen waarin een woord voorkomt met een bepaalde betekenis. Je wilt dat Google door trainingphrases begrijpt wat voor betekenis dat woord heeft zodat Google dit woord kan extraheren. 

Samenwerken binnen de UI kan lastig zijn. Het is één grote SPA (Single-page-app). We zijn daar tijdens de minor natuurlijk ook heel veel mee bezig en hebben nu ook gelijk gezien dat een SPA problemen kan veroorzaken als je met meerdere personen tegelijk binnen Dialogflow werkt.

#### Condities
Conditionele logica was best een uitdaging. Met conditionele logica bedoelen bijv. een actie uitvoeren op basis van de gebruiker zijn of haar input. De flow van het verhaal liep een tijd lang goed. Totdat er wordt gevraagd om een bepaald cijfer. Als het antwoord hoger of lager dan dat cijfer zou zijn moest de Assistant op basis daarvan antwoord geven. We dachten een tijd dat we dan toch niet onder de webhooks uit zouden komen. Dus toen zijn we daar nog een flinke tijd mee bezig geweest.

Maar dat voor nu ook niet het gewenste resultaat.

Uiteindelijk hebben we het toch voor elkaar gekregen om het stukje conditionele logica te verplaatsen naar de UI.


#### Taal
De taal van het Google account waarmee wordt ingelogd bepaald ook

#### Fallback loops
Als een intent niet de juiste input ontvangt, kun je gebruik maken van een fallback intent. Binnen de fallback zou je bijv. de gebruiker een hint kunnen geven, de vraag opnieuw kunnen stellen of de "fout" op een andere manier af kunnen vangen.

## Privacy
Binnen de AVG (algemene voordering gegevensbescherming) wordt er onderscheid gemaakt tussen spraakherkenning en stemherkenning. Stemherkenning wordt toegepast door bv. Siri van Apple. 

"Omdat personen op basis van stemherkenning onderscheiden kunnen worden, wordt stemherkenning onder de AVG aangemerkt als een biometrisch gegeven. Het verwerken van biometrische gegevens is in beginsel verboden." 
Adwise Internetmarketing. (z.d.)

### Wat gebruiken wij aan data?
Wij slaan persoonlijk niets op aan data. We nemen alleen bepaalde input van de user voor een tijdje mee gedurende het gesprek om die later weer in te zetten in het gesprek. We vragen bijvoorbeeld: "Wat is je naam?" zodat we de gebruikers later in de flow kunnen aanspreken met hun naam. Maar als het gesprek opnieuw start wordt bestaan de eerder genoemde namen niet meer.

Maar als het gesprek is afgelopen wordt er niets opgeslagen door onszelf. En de variabelen "bestaan" dan ook niet meer. Die leven alleen tijdens één sessie, één gesprek / flow. 

### Maar wat gebruikt Google aan data? Dialogflow? Firebase?
Echter kunnen wij niet bewijzen wat Google precies bijhoudt van alle voice input. We hebben wel geleerd dat Google beschikt over een enorme NLP (natural language processing)

Adwise Internetmarketing. (z.d.). Voice Assistant in privacy perspectief. Geraadpleegd op 4 maart 2020, van 

[https://www.considerati.com/nl/kennisbank/voice-assistants-in-privacy-perspectief.html](https://www.considerati.com/nl/kennisbank/voice-assistants-in-privacy-perspectief.html)
