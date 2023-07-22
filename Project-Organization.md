# Project Structure
The goal of this project stucture is to achieve modularity and isolation of functionalities, ensuring that changes to one part of the codebase have minimal or no impact at all on the rest of the code. By organizing the project into distinct modules and components, each responsible for specific tasks, developers can work on individual features or functionalities without interfering with other parts of the application. This isolation allows for easier maintenance, testing, and scalability, as well as reducing the risk of unintended side effects when making changes. 

**The project is a blend of three architectural styles that overlap:**
<table>
 <tr>
    <th>Clean Architecture</th>
    <th>Onion Architecture</th>
    <th>Hexagonal Architecture</th>
  </tr>
  <tr>
    <td><img src="https://miro.medium.com/v2/resize:fit:300/0*qO9HNhWOpEDGk0kW.jpg" alt="Clean Architecture"></td>
    <td><img src="https://dz2cdn1.dzone.com/storage/temp/4436217-kolka.png" width='300px' alt="Hexagonal Architecture"></td>
    <td><img src="https://miro.medium.com/v2/resize:fit:300/format:webp/1*NfFzI7Z-E3ypn8ahESbDzw.png" alt="Onion Architecture"></td>
  </tr>
</table>

Based on this architectures, it contains 6 layers:**

1. **API:** The API serves as the interface that allows clients to communicate and interact with the system. It defines a set of endpoints and functionalities that clients can access to request data, perform actions, and retrieve responses from the system.
2. **Application:** The Application Layer contains interfaces or abstract classes that define what the system can do, but not how it will do it.
3. **Implementation:** The Implementation Layer contains the actual implementations of the application-specific logic defined in the Application Layer.
4. **DataAccess:** The DataAccess Layer is responsible for communication between the application's business logic and the data storage mechanism, such as a database. It is a critical component of every C# application that interacts with a data storage system. It contains components such as migrations, configurations, database connections, and other functionalities related to data access and database interactions.
5. **Domain:** The Domain is the most crucial layer where the fundamental concepts of the system are defined. It must not depend on other layers and should rely solely on the .NET Framework and classes defined internally.
6. **Tests:** The purpose of the testing layer is to ensure the quality and correctness of a software application by confirming that it behaves as expected in various scenarios and use cases. It consists of a set of tests designed to verify that the software code produces the expected results. These tests are created to evaluate the application's functionalities and potential error scenarios.

![image](https://github.com/kristinaglisovic/staropticblogvuejs/assets/58527805/a6b4e1d0-4866-4947-b8d4-7ddb73324d42)


# Layer connectivity

* The rule is that each layer can "see" any layer below it and vice versa, meaning it cannot see the layer above it.

* This implies that the most important layer should be the least dependent. In other words, all other layers can depend on it, while it should not depend on any other layer and should not be subject to changes due to changes in other layers.

* This is crucial to prevent the system from "falling apart" or becoming obsolete and non-functional as technology advances (the system remains "locked" into outdated technologies).

# Conclusion:
**Organize the code in a way that the system minimally depends on things that are subject to change.**
