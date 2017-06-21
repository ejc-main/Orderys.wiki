## Proposal
-Overview/definition
→ an extensible order management tool for customers and vendors
        → designed to provide small businesses with a cost effective way to supervise or track current orders(business transactions/services?) and 
-->customers with realistic order fulfillment (wait) times
//and a way to order

## User Stories
### General: (38 hr)
- register, login/logout (2 hr)
- view and edit account information
- paypal integration (8 hr)
- DB design (4 hr)
- upload images//blob stuff (8 hr)
- View design (8 hr)
- inventory tracking (8 hr - lowest priority) 


### Customers: (25 hr)
- place orders (2 hr)
- customize orders (4 hr)
- cancel orders (1 hr)
- place delayed orders/schedule orders (4 hr)
- search for items to order (4 hr)
- get notified when their orders are completed (2 hr)
- rate order items and locations (8 hr)


### Employees: (16 hr)
- can do anything customers can (2 hr)
- view active orders (8 hr)
- mark orders as being handled by themselves (2 hr)
- mark orders as complete (2 hr)
-can assign themselves a station (2 hr)


### Managers: (26 hr)
- can do anything employees can (2 hr)
- can register their restaurant (2 hr)
- managers can edit the menu for their restaurant (8 hr)
- can add employees to their restaurant (2 hr)
- can setup restaurant stations (4 hr)
- can view data plots for ordering trends (8 hr)

## Sprint Planning
### Sprint 1
* Database design 
* View design {do a pop) 
* Most of service and DAO layers
* User registration, login, logout
* → confirmation email
* Restaurant registration
* Core adding items to menus
* Order placement, customization, scheduling, cancellation


### Sprint 2
* Whatever doesn’t get finished in first sprint
* Managers add employees and setup restaurant stations
* Employees assign themselves to stations
* Employees view active orders, mark orders as in progress and completed
* Customers can search for order items and locations
* Customers can rate orders
* Paypal integration
* Image uploading/blob stuff
* Additional adding items to menus
* Order trends data visualization
* Inventory tracking (depending on our mood)



### TECHNOLOGY STACK:
- [Jamie] AWS RDS
- [Eric] (GitHub, Slack)
- [Mark/Chantel/Eric/Jamie] CI/CD pipeline (EC2, Maven, Jenkins)
- [Jamie] Hibernate
- [Everyone] Spring MVC
- [Eric] jQuery/AJAX
- [Mark] AngularJS
- [Chantel] Bootstrap //AngularBootstrap
- [Jim] Logging with Log4J 
- [Jim] (Test-Driven Development) unit testing with JUnit 
- [everyone] Trello