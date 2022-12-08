This app will control and handle the functionality of the Furniture factory.

* Models
> * Employee
> * Manager
> * Task
> * Materials
> * Furniture
> * JobPlan
> * Budget
> * Order
> * Invoices

View to define

- The Manager should be able to create a Furniture
- The Manager should be able to create a JobPlan
- The Manager And the Employee Should be able to see the Jobs for this week
- The Manager should see how many hours his Employees have worked

View to define

- The Manager should be able to create a Furniture
- The Manager should be able to create a JobPlan
- The Manager And the Employee Should be able to see the Jobs for this week
- The Manager should see how many hours his Employees have worked
- The Manager should be able to create a Budget
- The Manager should be able to assign Tasks to Employees
- The Manager should be able to assign Materials to Tasks
- The Employee should be able to view his Tasks
- The Employee should be able to check how many hours he has worked
- The Employee should be able to check what Materials he needs
- The Manager should be able to create Orders
- The Manager should be able to view the Paylist of Employees

URLs

- /furniture/create/  - POST request to create a Furniture
- /jobplan/create/  - POST request to create a JobPlan
- /jobs/  - GET request to view the Jobs for this week
- /hours/  - GET request to view the number of hours the Employees have worked
- /budget/create/  - POST request to create a Budget
- /task/create/  - POST request to assign a Task to an Employee
- /materials/create/  - POST request to assign Materials to a Task
- /task/view/  - GET request for Employees to view their Tasks
- /hours/view/  - GET request for Employees to view their Hours
- /materials/view/  - GET request for Employees to view their Materials
- /order/create/  - POST request to create an Order
- /invoices/view/  - GET request for Manager to view the Invoices of Employees

