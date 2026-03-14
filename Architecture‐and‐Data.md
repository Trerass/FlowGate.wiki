# Architecture and Data

This section presents the architecture and data views of FlowGate for the current sprint deliverable.

## 1.1 Deployment Diagram

![Deployment Diagram]
![s2](https://github.com/user-attachments/assets/63278897-8033-46c3-a76e-c7e4b3b09dcc)


### Deployment Description
The current FlowGate repository is implemented as a Django web application. The system is organized around a web client interface, an application layer implemented in Django, and a local persistence layer based on SQLite. The architecture also considers integration with external services such as camera input, weather data, and digital payment providers as part of the target system design.

### Main Nodes
- **Client Device / Browser**
  - Accesses the FlowGate interface through the web application.

- **Django Application Server**
  - Runs the application logic, routing, and page rendering.

- **Persistence Layer**
  - Stores system data using SQLite in the current repository version.

- **Camera Input Service**
  - External source considered for parking and congestion-related data.

- **Weather Data Service**
  - External source considered for recommendation support.

- **External Payment Gateway**
  - External service considered for digital parking payments.

---

## 1.2 Component Diagram

![Component Diagram]
![s](https://github.com/user-attachments/assets/0839f4ae-454f-4216-8003-c2d282d83234)


### Component Description

#### FlowGate Web Interface
Provides the user-facing pages of the application.

#### Request Routing & Views
Connects user requests with the corresponding business logic and templates.

#### User Authentication Module
Represents the planned access-control component in the target architecture.

#### Payment Processing Module
Represents the planned parking payment component in the target architecture.

#### Smart Recommendation Engine
Processes traffic and weather-related information to generate recommendations.

#### Parking Status Manager
Handles parking availability, occupancy logic, and waiting-time support.

#### Persistence / Database
Stores application data in the current implementation.

#### Camera Input Service
External component considered as an input source for parking data.

#### Weather Data Service
External component considered as an input source for recommendation support.

#### External Payment Gateway
External component considered for digital payment processing.

### Architectural Note
The current repository already includes implemented views for home, parking status, waiting time, heading-to-campus estimation, and recommendations. Some components shown in the diagram, such as authentication and payment processing, are included as part of the project’s target architecture and requirements, even if they are not fully exposed in the current URL configuration.

---

## 1.3 Data Model

![Data Model]
![diagrama2](https://github.com/user-attachments/assets/82ba2aa1-f6da-4d93-b16a-edf161cbbba3)


### Data Model Description
The data model supports the storage of parking-related information, system records, and application persistence needs. The current repository includes an SQLite database file, which indicates a persistence layer already configured for local development. The target model of the project also considers entities related to parking status, users, and payment information as part of the complete system design.