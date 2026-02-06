
Mobile Worker Incab Backend Services Project
## 🧩 OVERVIEW
 ## ⚙️ PURPOSE OF THE SYSTEM
MWI application is used for Collection (Pick up) and Deliveries (Consignments) of goods in Italy. Delivery is done from TNT depot to customer location whereas Pickup is done from Customer locations to TNT Depot. 
Drivers are the main business users of MWI applications. Drivers collect their day deliveries and collections data loaded into the devices and leave on their day job. MWI allows collection and delivery status updates to be captured by drivers using mobile devices and transmitted back to host systems.
 Business Benefits of MWI
•	Streamlined collection and delivery of consignments.
•	Devices can register to any Host (common systems or legacy systems).
•	Messaging architecture is independent of any third-party framework.
•	Offline processing, even when IBIS or hosts are down

## 🧩 SCOPE AND GOALS
To develop backend services to replace Broadbeam interface between application/devices and IBIS which was used to communicate devices to FedEx legacy host system (AS400/Fillali) and vice versa through existing IBIS system. This MWI-backend services will replicate the same functionality as Broadbeam and its limited serve only in Italy.    
## 🧩 STAKEHOLDERS
•	Android application team
•	Backend services 
•	IBIS team
•	Fillali 
•	Infra Team


## 🧩 API GATEWAY SERVICE
An API Gateway service is custom microservice created using Spring Cloud Gateway built on Spring WebFlux. It provides a single-entry point for routing requests to multiple backend services, much like Kong or NGINX, but tightly integrated into the Spring ecosystem suitable for handling tasks like monitoring and forwarding/routing traffic to the right microservice/backend-services. [Repository link](https://github.com/FedEx/eai-3541247-mwi-api-gateway-service)
## 🧩 DELIVERY SERVICE
The Delivery microservice provides endpoints to handle inbound requests from devices for device registration, device login, load scan, and the management of deliveries (consignments) of goods in Italy. It acts as the central service for processing delivery-related events and ensuring secure, reliable communication between devices and backend systems. [Repository link](https://github.com/FedEx/eai-3541247-mwi-delivery-service)
Key Functionalities:
•	Receiving JSON messages from devices: Handles inbound delivery-related events and requests in JSON format.
•	Data enrichment: Enhances incoming messages with metadata required for integration with IBIS.
•	Event publishing: Publishes enriched messages to Azure Event Hub for downstream processing and analytics.
•	Logging and metrics collection: Captures logs and operational metrics to support monitoring, troubleshooting, and performance optimization.

## 🧩 COLLECTION SERVICE
Like the Delivery microservice, the Collection microservice provides endpoints to handle inbound requests from devices for managing the collection of goods consignments in Italy. It serves as the central service for processing collection-related events and ensures secure, reliable communication between devices and backend systems.  [Repository link](https://github.com/FedEx/eai-3541247-mwi-collection-service)
Key Functionalities:
•	Receiving JSON messages from devices: Handles inbound collection-related events and requests in JSON format.
•	Data enrichment: Enhances incoming messages with metadata required for integration with IBIS.
•	Event publishing: Publishes enriched messages to Azure Event Hub for downstream processing and analytics.
•	Retrieve stored messages from Cosmos dB for unacknowledged messages.
•	Logging and metrics collection: Captures logs and operational metrics to support monitoring, troubleshooting, and performance optimization.



## 🧩 AZURE EVENT HUB (HUB TOPICS)
Azure Event Hubs is a big data streaming platform and event ingestion service that can receive and process millions of events per second. In Event Hubs, a namespace acts as a container for event hubs, which are conceptually like topics in messaging systems like Apache Kafka. These hubs (topics) allow producers to publish events and consumers to subscribe and process them in real time.
Key Functionalities:
•	Accepts enriched devices inbound requests events from Delivery/Collection Services.
•	Routes events to the IBIS Integration Service for processing to downstream IBIS inbound Queue.
Topic Names:
•	mwi.device.regi

## 🧩 IBIS INTEGRATION SERVICE
This is an integration microservice with the legacy IBIS system which listens the inbound requests event from Azure event-hub and processes the enriched request to IBIS system. It also stores the inbound processing failed message in azure cosmos DB. [Repository link](https://github.com/FedEx/eai-3541247-mwi-ibis-integration-service)
Key Functionalities:
•	Listening to events from Event Hub.
•	Enriching JSON requests into IBIS-compatible XML format.
•	Processing requests to IBM MQ (Inbound Queue) for legacy system processing.
•	Save the inbound processed failed messages in cosmos DB.
•	Captures logs and operational metrics to support monitoring, troubleshooting, and performance optimization.



## ⚙️ Dependencies