# TP7 – JMS avec ActiveMQ
 
Communication **asynchrone** entre un producteur et un consommateur via un **Topic JMS**, en utilisant un broker **ActiveMQ embarqué** (lancé directement depuis Java, sans installation externe).
 
---
 
## 📌 Objectifs
 
- Comprendre le rôle d'un broker de messages
- Mettre en place le modèle **publish / subscribe** avec un Topic
- Manipuler l'API JMS : `ConnectionFactory`, `Connection`, `Session`, `MessageProducer`, `MessageConsumer`, `MessageListener`
- Comprendre la persistance des messages et les sessions transactionnelles
 
---
 
## 🏗️ Architecture
 
```
┌────────────────┐   publie    ┌──────────────────────┐   notifie   ┌────────────────┐
│  JMSProducer   │ ──────────► │  Broker ActiveMQ     │ ──────────► │  JMSConsumer   │
│                │             │  Topic : TP7.TOPIC   │             │ (MessageListener)
└────────────────┘             │  tcp://0.0.0.0:61616 │             └────────────────┘
                               └──────────────────────┘
```
 
## 📁 Structure du projet
 
```
.
├── .github/          # Workflow GitHub Actions (CI)
├── src/              # Code source Java
├── screens/          # Captures d'écran de l'exécution
├── pom.xml           # Configuration Maven
└── README.md
```
 
| Classe | Rôle |
|---|---|
| `EmbededActiveMQ` / `BrokerStarter` | Démarre le broker ActiveMQ embarqué sur `tcp://0.0.0.0:61616` |
| `JMSConsumer` | S'abonne au topic `TP7.TOPIC` et reçoit les messages via un `MessageListener` |
| `JMSProducer` | Publie le message `Hello World! From: Bechir ben Hammouda` (non persistant, session transactionnelle) |
 
---
 
## ⚙️ Prérequis
 
- JDK (version définie dans le `pom.xml`)
- Maven 3.x
- Un IDE (IntelliJ, Eclipse, VS Code…) ou la ligne de commande
 
## ▶️ Exécution
 
> ⚠️ **L'ordre est important** : le consumer doit être démarré **avant** le producer.
 
1. **Lancer le broker** : exécuter `BrokerStarter.java`
2. **Lancer le consumer** : exécuter `JMSConsumer.java`
3. **Lancer le producer** : exécuter `JMSProducer.java`
 
Compilation préalable (optionnelle) :
 
```bash
mvn clean compile
```
 
## 🖥️ Résultat attendu
 
Dans la console du consumer :
 
```
Message reçu : Hello World! From: Bechir ben Hammouda
```
 
---
 
## 📸 Captures d'écran (preuves d'exécution)
 
Les captures ci-dessous montrent que le code a bien été **exécuté et testé**.
 
### 1️⃣ Démarrage du broker ActiveMQ
Le broker démarre et écoute sur le port `61616`.
 
<p align="center">
  <img src="https://github.com/user-attachments/assets/b92bf5cd-9353-492c-b4e7-b04c160ebd85" alt="Broker ActiveMQ démarré" width="90%">
</p>
### 2️⃣ Démarrage du consumer
Le consumer s'abonne au topic `TP7.TOPIC` et attend les messages.
 <p align="center">
  <img  src="https://github.com/user-attachments/assets/713cb3ce-2a22-4aca-a27a-2f068741767a" />

</p>

### 3️⃣ Envoi du message par le producer
Le producer publie le message `Hello World! From: Bechir ben Hammouda`.
 <p align="center">
  <img  src="https://github.com/user-attachments/assets/04ffb034-f3ed-4b34-9c03-f4495ae3ea83" />

</p>

 
---
 
## 📝 Synthèse
 
### Rôle du broker
Le broker est l'**intermédiaire** entre les producteurs et les consommateurs : il reçoit les messages, les stocke temporairement et les distribue aux destinataires. Il **découple** les deux parties : le producteur n'a pas besoin de connaître le consommateur ni d'attendre sa réponse.
 
### Topic vs Queue
 
| | **Topic** | **Queue** |
|---|---|---|
| Modèle | Publish / Subscribe | Point à point |
| Destinataires | **Tous** les abonnés actifs reçoivent le message | **Un seul** consommateur reçoit le message |
| Usage typique | Notifications, diffusion d'événements | Distribution de tâches, traitement de commandes |
 
Dans ce TP, on utilise un **Topic** (`TP7.TOPIC`) : chaque consumer abonné reçoit une copie du message.
 
### Effet de `NON_PERSISTENT`
Avec `DeliveryMode.NON_PERSISTENT`, les messages sont gardés **en mémoire uniquement** et ne sont pas écrits sur disque. C'est **plus rapide**, mais les messages sont **perdus** si le broker s'arrête ou redémarre. Avec `PERSISTENT`, ils survivent à un redémarrage du broker.
 
### Pourquoi lancer le consumer avant le producer ?
L'abonnement au topic est **non durable** : un consumer ne reçoit que les messages publiés **pendant qu'il est connecté et abonné**. Si le producer publie avant que le consumer soit abonné, le message est **perdu** pour ce dernier. (Une souscription durable permettrait de rattraper les messages manqués.)
 
### Rôle de `commit()` dans une session transactionnelle
Avec `createSession(true, ...)`, les messages envoyés sont **regroupés dans une transaction** et ne sont réellement transmis au broker qu'au moment du `session.commit()`. Sans `commit()`, **aucun message n'est livré**. En cas de problème, `rollback()` annule l'envoi.
 
---
 
## 🛠️ Technologies
 
- Java
- Apache ActiveMQ (broker embarqué)
- JMS (Java Message Service)
- Maven
- GitHub Actions
 
## 👤 Auteur
 
**Bechir Ben Hammouda** – TP7 JMS
 
