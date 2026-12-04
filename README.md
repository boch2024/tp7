# TP7 - JMS avec ActiveMQ

## Description
Communication asynchrone producteur / consommateur via un Topic JMS, avec un broker ActiveMQ embarque.

## Structure
- `EmbededActiveMQ` / `BrokerStarter` : demarre le broker (tcp://0.0.0.0:61616)
- `JMSConsumer` : s'abonne au topic `TP7.TOPIC` avec un MessageListener
- `JMSProducer` : publie "Hello World! From: [Nom]" (non persistant, session transactionnelle)

## Execution
1. Executer `BrokerStarter.java`
2. Executer `JMSConsumer.java`
3. Executer `JMSProducer.java`

## Captures d'ecran
![Broker](screens/broker.png)
![Consumer](screens/consumer.png)
![Producer](screens/producer.png)

## Synthese
A completer : role du broker, difference Topic / Queue, effet de NON_PERSISTENT,
necessite de lancer le consumer avant le producer (abonnement non durable),
role du commit() dans une session transactionnelle.
