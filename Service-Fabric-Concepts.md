# Service fabric programming models
1. Reliable services - Kind of console application.
   - Stateless
   - Stateful
1. Reliable actors
1. Guest executables - Port existing applications
1. Containers

# Service Lifecycle
Azure service fabric runtime         Service Instance
(Run exe and register service)           |
| Create instance                        |
| Initialize                             |
| ----------Ask to create listeners ->   |
| <-- Lister list -----------------------|
| 
|
| for each listener
| call open method
|------------------ Open () ------------>|
|----------------Run Async() ----------->|
|
| ------- DO THE WORK--------------------|
|
| **Shutdown**
| Cancel the token
| Close the listeners ------------------>|
| destroy the class instance.