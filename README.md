# Architecture micro-services : gestion de factures

Activité Pratique N°2 : mise en œuvre d'une architecture micro-services avec Spring Cloud.

L'application gère des factures. Chaque facture appartient à un client et contient des produits. Un agent AI conversationnel, relié aux micro-services via MCP, permet aussi d'interroger ces données en langage naturel depuis Discord ou Telegram.

## Architecture

```mermaid
flowchart TD
    Angular[Client Angular] --> Gateway[gateway-service]
    Discord[Bot Discord] --> Agent[Agent AI]
    Telegram[Bot Telegram] --> Agent
    Agent -->|MCP| MCP[Serveur MCP]
    MCP --> Gateway
    Gateway --> Customer[customer-service]
    Gateway --> Inventory[inventory-service]
    Gateway --> Billing[billing-service]
    Billing -->|OpenFeign| Customer
    Billing -->|OpenFeign| Inventory
    Customer --> DB1[(customers-db)]
    Inventory --> DB2[(products-db)]
    Billing --> DB3[(bills-db)]
    Discovery[discovery-service : Eureka]
    Config[config-service] --> Git[(Dépôt Git de configuration)]
```

Pour garder le schéma lisible, deux liens n'y figurent pas :

- La gateway et les trois services métier s'enregistrent auprès d'Eureka.
- Les trois services métier lisent leur configuration auprès de `config-service`.

## Modules

| Module | Port | Rôle |
|---|---|---|
| `discovery-service` | 8761 | Annuaire Eureka |
| `config-service` | 9999 | Configuration centralisée |
| `customer-service` | 8081 | Gestion des clients |
| `inventory-service` | 8082 | Gestion des produits |
| `billing-service` | 8083 | Gestion des factures |
| `gateway-service` | 8888 | Point d'entrée unique |
| `mcp-server` | `<port>` | Outils MCP mis à disposition de l'agent |
| `ai-agent` | `<port>` | Agent conversationnel, bots Discord et Telegram |
| `angular-client` | 4200 | Interface web |

Le dossier `config-repo` contient les fichiers de configuration partagés.

## Technologies

- **Backend** : Java 21, Spring Boot 3.x, Spring Data JPA, Spring Data REST, Lombok, H2
- **Spring Cloud** : Gateway, Netflix Eureka, OpenFeign, Config
- **Agent AI** : Spring AI, Model Context Protocol (MCP)
- **Clients** : Angular, Discord, Telegram

## Modèle de données

| Service | Entité | Champs |
|---|---|---|
| `customer-service` | `Customer` | `id`, `name`, `email` |
| `inventory-service` | `Product` | `id`, `name`, `price`, `quantity` |
| `billing-service` | `Bill` | `id`, `billingDate`, `customerId`, `productItems` |
| `billing-service` | `ProductItem` | `id`, `productId`, `quantity`, `unitPrice` |

Chaque service possède sa propre base. `billing-service` ne stocke que les identifiants du client et des produits, puis récupère leurs détails avec OpenFeign.

## Installation et lancement

Prérequis : JDK 21, Node.js et Git.

```bash
git clone https://github.com/<utilisateur>/<nom-du-repo>.git
cd <nom-du-repo>
```

### 1. Démarrer les services

Lancer chaque service dans un terminal séparé, depuis son dossier, avec `./mvnw spring-boot:run` (`mvnw.cmd spring-boot:run` sous Windows).

Respecter cet ordre :

1. `discovery-service`
2. `config-service`
3. `customer-service` et `inventory-service`
4. `billing-service`
5. `gateway-service`
6. `mcp-server`, puis `ai-agent`

`billing-service` appelle les services clients et produits : ils doivent être visibles dans Eureka avant son démarrage.

### 2. Démarrer le client Angular

```bash
cd angular-client
npm install
npm start
```

L'interface est disponible sur http://localhost:4200.

### 3. Configurer l'agent AI

L'agent lit ses clés dans des variables d'environnement :

| Variable | Description |
|---|---|
| `LLM_API_KEY` | Clé du fournisseur de modèle |
| `DISCORD_BOT_TOKEN` | Jeton du bot Discord |
| `TELEGRAM_BOT_TOKEN` | Jeton du bot Telegram |

Ces valeurs sont secrètes et ne doivent jamais être ajoutées au dépôt.

## Utilisation

### Adresses utiles

| Outil | URL |
|---|---|
| Tableau de bord Eureka | http://localhost:8761 |
| Clients | http://localhost:8888/customer-service/api/customers |
| Produits | http://localhost:8888/inventory-service/api/products |
| Facture complète | http://localhost:8888/billing-service/bills/1 |
| Configuration d'un service | http://localhost:9999/customer-service/default |

### Exemple

Créer un client en passant par la gateway :

```bash
curl -X POST http://localhost:8888/customer-service/api/customers \
  -H "Content-Type: application/json" \
  -d '{"name": "Sara", "email": "sara@example.com"}'
```

## Routage de la gateway

### Configuration statique

Les routes sont déclarées une par une dans `application.yml` :

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: r1
          uri: http://localhost:8081
          predicates:
            - Path=/api/customers/**
        - id: r2
          uri: http://localhost:8082
          predicates:
            - Path=/api/products/**
```

### Configuration dynamique

Les routes sont déduites des services enregistrés dans Eureka, sans déclaration manuelle :

```java
@Bean
DiscoveryClientRouteDefinitionLocator locator(
        ReactiveDiscoveryClient rdc, DiscoveryLocatorProperties dlp) {
    return new DiscoveryClientRouteDefinitionLocator(rdc, dlp);
}
```

L'URL suit alors le format `http://localhost:8888/<nom-du-service>/<chemin>`. Les URL de ce README utilisent cette version. La propriété suivante permet d'écrire les noms de services en minuscules :

```properties
spring.cloud.gateway.discovery.locator.lower-case-service-id=true
```

## Configuration centralisée

`config-service` lit les fichiers de configuration dans un dépôt Git :

```properties
spring.cloud.config.server.git.uri=https://github.com/<utilisateur>/<repo-de-configuration>
```

- `application.properties` s'applique à tous les services.
- `<service>.properties` s'applique à un seul service.
- `<service>-dev.properties` et `<service>-prod.properties` s'appliquent selon le profil actif.

Après une modification poussée sur le dépôt, un service recharge sa configuration sans redémarrer :

```bash
curl -X POST http://localhost:8081/actuator/refresh
```

## Agent AI conversationnel

1. L'utilisateur pose une question sur Discord ou Telegram.
2. L'agent transmet la question au modèle de langage, avec la liste des outils MCP disponibles.
3. Le modèle choisit les outils à appeler.
4. Le serveur MCP interroge les micro-services et renvoie les données.
5. L'agent rédige la réponse.

Exemples de questions :

- « Quels sont les clients enregistrés ? »
- « Combien reste-t-il d'ordinateurs en stock ? »
- « Donne-moi le détail de la facture 1. »

## Travail demandé

1. Micro-service `customer-service`
2. Micro-service `inventory-service`
3. Gateway Spring Cloud Gateway
4. Configuration statique du routage
5. Annuaire Eureka Discovery Service
6. Configuration dynamique des routes
7. Service de facturation `billing-service` avec OpenFeign
8. Service de configuration
9. Agent AI conversationnel connecté via MCP
10. Clients Discord et Telegram
11. Client Angular

## Ressources

- [Vidéo : architecture micro-services, partie 1](https://www.youtube.com/watch?v=kOVHzN8I8e8)
- [Vidéo : architecture micro-services, partie 2](https://www.youtube.com/watch?v=-iM3J_mgqlM)
- [Vidéo : service de configuration](https://www.youtube.com/watch?v=-G2rcLMO1gQ)
- [Vidéo : agent AI et MCP](https://www.youtube.com/watch?v=YAS0wduB8bM)
- [Dépôt de référence](https://github.com/mohamedYoussfi/micro-services-app)

## Auteur

**<Votre nom>**

Activité encadrée par Mohamed YOUSSFI.
