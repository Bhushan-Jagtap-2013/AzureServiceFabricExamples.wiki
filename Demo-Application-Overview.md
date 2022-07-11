# Microservices Involved
- Product Catalog - Stateful 
- Checkout Service
- User Service (Actor)
- Web Server (API) - Stateless

# Normal App vs Reliable service - Equivalent 
- Both easy to write
- Both has great choice of libraries
- Both has no/less learning curve
- Reliable service in Azure service fabric (ASF)
     - Access ASF APIs like scalability etc.
     - Pluggable communication model - http, costume http
     - Access to reliable storage - Shared state
     - Simple programming model

# Installing Service Fabric
- Install in public cloud using web platform installer.

# Product catalog service
- Store information about product in entity calls with few fields.
- Install in developer workstation
- Install on owned machines
- Desing approach
   - One DB instance for all service
     - Sigle point of failure - SPOF
     - Scalability issues
     - No ownership division between services
     - hard to add/change withough refactoring other services.
     - Breaks independency services concept.
# Install Dependencies  
- Visual studio service fabric tools
- Service fabric SDK