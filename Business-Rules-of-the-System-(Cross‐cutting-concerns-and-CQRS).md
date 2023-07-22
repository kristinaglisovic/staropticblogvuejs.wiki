# Cross-cutting concerns
In the project, the following Cross-cutting concerns have been implemented, which are common to all use cases:

* **Exception Handling:** The application includes a mechanism to handle and manage errors or exceptions that may occur during its execution. Proper exception handling ensures that the system gracefully handles unexpected situations and maintains stability.

* **Logging:** The system logs relevant information, such as use case names, timestamps, user identities, success/failure statuses, and additional data, to record the application's behavior and activities. This logging capability aids in troubleshooting, auditing, and monitoring the application.

* **Validation:** The project implements data validation to ensure that input data and user actions comply with specific rules and constraints. Validating data helps maintain data integrity and prevents the system from processing invalid or malicious data.

* **Authorization:** Ensures that users can only perform actions they are authorized to based on their privileges and roles.

* **Execution Duration Tracking:** The project includes functionality to monitor and track the execution time of critical operations or use cases.

# CQRS (Command and Query Responsibility Segregation) usage in project

* In the project, the CQRS (Command And Query Responsibility Segregation) pattern has been utilized, which separates read and write operations for the data store.
* Correctly implementing CQRS in software can indeed enhance its performance, scalability, and security.

<table>
 <tr>
    <th>IUseCase</th>
    <th>IQuery</th>
    <th>ICommand</th>
  </tr>
  <tr>
    <td><img src="https://github.com/kristinaglisovic/staropticblogvuejs/assets/58527805/99119c1b-d619-47c9-8d7b-0314e53c0a91" width='300px'></td>
    <td><img src="https://github.com/kristinaglisovic/staropticblogvuejs/assets/58527805/2e402205-6c4f-49e3-9080-6b64b555111e" width='300px'</td>
    <td><img src="https://github.com/kristinaglisovic/staropticblogvuejs/assets/58527805/494dab30-c20d-4db1-9b5d-50eec33ac15f" width='300px'></td>
  </tr>
</table>

<table>
 <tr>
    <th>Example of an interface that inherits from ICommand</th>
    <th>Example of an interface that inherits from IQuery</th>
    <th>Calling an interface in a controller</th>
    <th>Creating a Use Case</th>
  </tr>
  <tr>
    <td><img src="https://github.com/kristinaglisovic/staropticblogvuejs/assets/58527805/fea99329-e141-4121-aeed-e9946018c173" width='500px'></td>
    <td><img src="https://github.com/kristinaglisovic/staropticblogvuejs/assets/58527805/e993e850-9727-4e20-9102-007dedcc420f" width='500px'</td>
    <td><img src="https://github.com/kristinaglisovic/staropticblogvuejs/assets/58527805/84846585-a529-494a-b22b-adc87b9757d6" width='500px'></td>
    <td><img src="https://github.com/kristinaglisovic/staropticblogvuejs/assets/58527805/bc8bb72e-bd31-42f9-903b-615b35efdcf7" width='500px'></td>
  </tr>
</table>