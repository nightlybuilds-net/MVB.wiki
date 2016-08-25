# ModelBinder Layer

*The core of MVB Architecture.*

Lo *strato dei ModelBinder* risiede immediatamente al di sotto dello strato di interfaccia, è agnostico rispetto alla piattaforma ed è composto da una serie di ModelBinder che possono comunicare tra loro.

Un *ModelBinder* è un piccolo componente autoconsistente che svolge un'attività applicativa circoscritta, lavora esclusivamente su astrazioni utilizzando servizi, risorse e repository. Espone un modello
Espone esclusivamente i metodi necessari a ricevere gli input di interfaccia i quali eseguiranno un compito e modificheranno le proprietà del binder. 


##Riepilogo

Strato ModelBinders:

 - risiede immediatamente sotto lo strato di interfaccia
 - è composto da una serie di ModelBinder
 - può essere immaginato come lo strato finale di un'applicazione senza interfaccia

ModelBinder:

 - gestisce una specifica funzionalità dell'applicazione
 - espone esclusivamente metodi per ricevere input da interfaccia
 - i metodi 

The ModelBinder Layer is the top 
The ModelBinder Layer is the very top level of MVB Architecture, it's platform agnostic 