# Service fabric programming models
1. Reliable services - Kind of console application.
   - Stateless
   - Stateful
1. Reliable actors
1. Guest executables - Port existing applications
1. Containers

# Service Lifecycle
**Initialization**
- Create service instance and then ask to create listeners and gets the list back. Call Open() on each lister and then call RunAsync() with Cancellation Token.

**Termination**
- Cancels the token then close all the listeners. Destroy the class instance. 

Fail to honor cancellation will lead to service being reported as unhealthy and scaling issues. 

# Local Storage
- Provides replicated local storage.
- Need reference to IReliableStateManager

# Generic questions
- Where to find port for running service?

    ServiceMenifest.xml -> Endpoint