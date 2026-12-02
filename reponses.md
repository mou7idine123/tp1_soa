# TP1 - SOAP et WSDL

## Partie A - Code-first

### Étape 1

Q1. Quelle annotation fait de EmpruntService un service web ? Quelle annotation fait de LivreIndisponibleException une erreur déclarée dans le contrat ?

R1. @WebService fait de EmpruntService un service web. @WebFault fait de LivreIndisponibleException une faute déclarée dans le contrat WSDL.

Q2. Pourquoi les classes de données doivent-elles avoir un constructeur vide ?

R2. Parce que JAXB a besoin d'un constructeur vide pour créer les objets lors de la désérialisation XML vers Java.

### Étape 2

Q1. Quelle est l'URL du service ? Quelles sont les deux opérations et leurs messages d'entrée et de sortie ?

R1. URL du service : http://localhost:8080/bib/EmpruntService

Opérations :
- emprunterLivre : entrée emprunterLivre (idAdherent, isbn), sortie emprunterLivreResponse (emprunt), faute LivreIndisponibleException.
- rendreLivre : entrée rendreLivre (numeroEmprunt), sortie rendreLivreResponse (penalite).

Q2. Quel style (document ou rpc) et quel use (literal ou encoded) le binding déclare-t-il ? Est-ce du SOAP 1.1 ou 1.2 ?

R2. style="document", use="literal", et c'est SOAP 1.1.

Q3. Quel type XSD a été généré pour isbn et pour dateRetour ? La règle de format de l'ISBN apparaît-elle ?

R3. isbn et dateRetour sont générés en xs:string. La règle de format de l'ISBN n'apparaît pas dans le XSD généré.

Q4. Dans la requête SoapUI, les paramètres idAdherent et isbn portent-ils un préfixe d'espace de noms ?

R4. Non, les paramètres locaux idAdherent et isbn ne portent pas de préfixe d'espace de noms.

Q5. Dans l'onglet Raw, où voyez-vous HTTP, XML, SOAP ? Quel rôle joue chacun de ces standards, et quel rôle joue le WSDL ?

R5. HTTP apparaît dans les en-têtes et la ligne de requête/réponse, il transporte le message. XML apparaît dans le contenu du message, il structure les données. SOAP apparaît dans Envelope/Body/Header/Fault, il définit le format du message. Le WSDL décrit le contrat du service (opérations, messages, types, binding, adresse), il n'est pas dans l'échange Raw.

### Étape 3

Q1. Pourquoi la requête utilise-t-elle POST, même pour lire une information ?

R1. Parce que SOAP envoie le message XML dans le corps HTTP, donc on utilise POST même pour une opération de lecture.

Q2. Le bloc jeton du Header a-t-il empêché le traitement ? Pourquoi ?

R2. Non. Sans mustUnderstand="1", le service peut ignorer le header qu'il ne traite pas.

Q3. Que répond le service au message SOAP 1.2 ? Expliquez avec le binding lu à l'étape 2.

R3. Le service répond HTTP 415 Unsupported Media Type. Le binding est SOAP 1.1, donc il n'accepte pas un message SOAP 1.2.

Q4. Listez les cinq erreurs du dernier message et leur correction. Certaines ne déclenchent aucune erreur côté serveur : lesquelles, et pourquoi ?

R4.
1. soap:envelope en minuscule -> soap:Envelope. Erreur détectée.
2. Namespace bib incorrect (supnum.mr/bibliotheque) -> http://supnum.mr/bib. Peut ne pas causer une erreur de parsing immédiate, mais le message ne correspond pas au contrat.
3. Body avant Header -> Header doit venir avant Body. Pas toujours bloquant, mais incorrect.
4. numero au lieu de numeroEmprunt -> numeroEmprunt. Peut passer le parsing mais donner une valeur null côté service.
5. </rendreLivre> sans préfixe bib -> </bib:rendreLivre>. Erreur XML/namespace.

Message corrigé dans xml/04-message-corrige.xml.

### Étape 4

Q1. Pour les cas 1 et 2, quels faultcode et faultstring recevez-vous, et quel code HTTP ?

R1. Cas 1 (ISBN invalide 978-2-10) : HTTP 500, faultcode S:Client, faultstring "ISBN mal formé : 978-2-10".
Cas 2 (ISBN indisponible 978-2-10-074444-4) : HTTP 500, faultcode S:Server, faultstring "Livre indisponible".

Q2. Dans le cas 2, que contient <detail> ? Où sa structure est-elle décrite dans le WSDL ?

R2. Le detail contient l'élément LivreIndisponible avec isbn et retourPrevu. Sa structure est décrite dans le WSDL/XSD via la fault déclarée sur l'opération emprunterLivre et le type lié à @WebFault.

Q3. Quel code JAX-WS a-t-il choisi pour le livre indisponible ? Est-ce une erreur du client ou du serveur ? Qu'auriez-vous choisi ?

R3. JAX-WS a renvoyé S:Server. C'est classé côté serveur. C'est une erreur métier; j'aurais préféré une faute métier claire, mais techniquement le choix dépend de la convention. Le plus important est que le contrat décrive bien la faute.

Q4. Que se passe-t-il avec mustUnderstand="1" ? Et avec "0" ?

R4. Avec mustUnderstand="1", le service renvoie une Fault MustUnderstand. Avec "0", le message est traité normalement.

Q5. Quelle différence voyez-vous entre votre Fault 1.2 et les Faults 1.1 reçues ?

R5. SOAP 1.1 utilise faultcode/faultstring/detail. SOAP 1.2 utilise Code/Value, Reason/Text xml:lang et Detail. Les codes changent aussi : Client -> Sender, Server -> Receiver.

## Partie B - Contract-first

### Étape 5

Q1. Dans ce WSDL, retrouvez l'opération, son message de fault et l'action SOAP à envoyer.

R1. Opération : emprunterLivre dans le portType EmpruntPortType.  
Message de fault : LivreIndisponibleFault (wsdl:fault name="LivreIndisponible").  
Action SOAP : http://supnum.mr/bib/emprunterLivre.

Q2. Quelle est la signature de emprunterLivre dans EmpruntPortType ?

R2. public EmpruntType emprunterLivre(String idAdherent, String isbn) throws LivreIndisponibleFault;

Q3. Quel type Java a été généré pour dateRetour ? Comparez avec la partie A.

R3. En Partie B, dateRetour est généré en XMLGregorianCalendar (type xs:date dans le WSDL). En Partie A, il était généré en String.

Q4. Quel est le nom de la classe d'exception générée, et d'où vient ce nom dans le WSDL ?

R4. La classe générée est LivreIndisponibleFault. Le nom vient du message de fault du WSDL : wsdl:message name="LivreIndisponibleFault".

### Étape 6

Q1. Le WSDL publié est-il celui que vous avez fourni ? Contient-il le motif de l'ISBN et le type xs:date ?

R1. Oui, avec wsdlLocation="wsdl/EmpruntService.wsdl", le service publie le WSDL fourni. On retrouve bien le pattern IsbnType et xs:date.

Q2. Avez-vous dû modifier 01-emprunter.xml pour qu'il fonctionne ici ? Pourquoi ?

R2. Oui. Dans le WSDL de la Partie B, elementFormDefault="qualified", donc les éléments idAdherent et isbn doivent avoir le préfixe bib:. Dans la Partie A, ils étaient non qualifiés.

Q3. Sans @SchemaValidation, l'ISBN 978-2-10 est-il refusé ? Et avec ? Quelle Fault obtenez-vous ?

R3. Sans @SchemaValidation, l'ISBN 978-2-10 n'est pas refusé, la requête passe.  
Avec @SchemaValidation, il est refusé. On obtient une Fault SOAP avec faultcode S:Client et un message SAXParseException indiquant que la valeur ne respecte pas le pattern IsbnType.

Q4. Retirez wsdlLocation de l'annotation et redémarrez : qu'est-ce qui change dans le WSDL publié ?

R4. Sans wsdlLocation, JAX-WS publie un WSDL généré au runtime au lieu du WSDL fourni. Le WSDL publié change de forme (par exemple import de schéma généré) et peut ne plus refléter exactement le contrat écrit à la main comme on le veut.

## Conclusion

Q1. Citez deux différences que vous avez observées entre le WSDL de la partie A et celui de la partie B.

R1. En Partie A, isbn/dateRetour étaient en xs:string et le schéma n'avait pas le pattern ISBN. En Partie B, isbn utilise IsbnType avec pattern et dateRetour utilise xs:date. Aussi, la Partie B a elementFormDefault="qualified", alors que la Partie A générait des éléments locaux non qualifiés.

Q2. Si on renomme le champ dateRetour dans le code, quel projet voit son contrat changer ? Quel risque pour les clients ?

R2. Le projet code-first (Partie A) voit son contrat/WSDL changer, car il est généré depuis le code. Le risque est de casser les clients qui utilisent encore l'ancien nom.

Q3. Quelle approche choisiriez-vous pour le service Paiement, appelé par Scolarité (.NET), Bibliothèque (PHP) et le portail (Node.js) ? Et pour un prototype interne de deux jours ?

R3. Pour le service Paiement utilisé par plusieurs systèmes/langages, je choisis contract-first. Pour un prototype interne de deux jours, je choisis code-first.
