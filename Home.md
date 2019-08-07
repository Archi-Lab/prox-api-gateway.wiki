# Api Gateway

Dieser Service ist Teil von dem System [Prox](https://github.com/Archi-Lab/prox-documentation/wiki).



Dieser Service kümmert sich darum, Routen zu definieren. Er ist der einzige "Entry Point" in das Backend. Er beinhaltet die Addresse für den Service Discovery Service als config Datum. Alle erlaubten Routen zu allen Services sind [hier](https://github.com/Archi-Lab/prox-api-gateway/blob/master/src/main/resources/application.yml) definiert. Es wird Zuul verwendet.

Dieser Service hat keine von außerhalb erreichbaren Endpoints.

