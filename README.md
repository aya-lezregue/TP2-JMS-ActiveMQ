# TP2 - JMS avec Spring Boot et ActiveMQ (Artemis/Classic) externe

## Objectifs (selon énoncé)
- Développement d'un producer JMS : `@EnableJms`, `JmsTemplate`
- Développement d'un consumer JMS en mode asynchrone : `@JmsListener`
- Envoyer/Réceptionner un objet Java `Commande` à travers le broker ActiveMQ externe
- Démonstration Queue (point-to-point) et Topic (publish/subscribe)

## Prérequis
- JDK 17
- Docker

## Lancer ActiveMQ (Artemis/Classic) via Docker
```bash
docker run -d --name activemq -p 61616:61616 -p 8161:8161 apache/activemq-classic:latest
```
Console d'administration : http://localhost:8161/admin (login: `admin` / `admin`)

## Lancer l'application
```bash
mvn spring-boot:run
```
L'application démarre sur le port `8081`.

## Tests (PowerShell)
### 1) Queue - commande valide
```powershell
Invoke-RestMethod -Method Post -Uri http://localhost:8081/api/commandes `
  -ContentType "application/json" `
  -Body '{"id":"CMD-001","client":"Alice","montant":99.90}'
```
Résultat attendu : `Commande envoyée : CMD-001`

### 2) Queue - commande en erreur (montant négatif)
```powershell
Invoke-RestMethod -Method Post -Uri http://localhost:8081/api/commandes `
  -ContentType "application/json" `
  -Body '{"id":"CMD-ERR","client":"Bob","montant":-5}'
```
Le message est relivré plusieurs fois puis part en Dead Letter Queue (`ActiveMQ.DLQ`).

### 3) Topic - notification (Email + SMS)
```powershell
Invoke-RestMethod -Method Post -Uri "http://localhost:8081/api/notifications?message=Promo%20du%20jour"
```
Résultat attendu : `Notification publiée` (les deux abonnés Email et SMS reçoivent le message).

## Structure
- `model/Commande.java` : objet échangé
- `config/JmsConfig.java` : converter JSON + JmsTemplate queue/topic + topicListenerFactory
- `producer/CommandeProducer.java` : envoi queue/topic
- `consumer/CommandeConsumer.java` : listeners queue/topic
- `controller/CommandeController.java` : API REST de test
