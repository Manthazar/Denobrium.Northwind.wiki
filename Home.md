> [!IMPORTANT]
> Northwind Trades and underlying data are pure fiction. Similarities to existing individuals and entities are not intended.
>
> Denobrium Northwind is a show-case, a sandbox, conversation opener and incubator for all technical aspects which are typical business use cases. It is based on Microsoft's Northwind data store [sql](https://learn.microsoft.com/en-us/dotnet/framework/data/adonet/sql/linq/downloading-sample-databases).

# Scopes
Denobrium Northwind aims to represent an entire business application around whatever Northwind Trades is trading with. We will touch base on many technologies and demonstrate how they can be embedded into an existing or new application platform. It will have tooling for employees, analysts, operators and a frontend for suppliers to maintain their products.

**In essence it remains though a market place platform ** (from which quite already a few exist) where orders can be placed for products.

# Roadmap
As project feasibility it has been decided that several milestones and MVPs should be produced in order to continuously deliver value and reduce the time to market at the same time. As always, we prefer to deliver value over following a plan, but having a plan remains a good practice anyway:

> [!NOTE]
> We follow here a hybrid cloud strategy because we are start-up and it can be healthy to keep all options available (as to the target cloud provider for instance). Regardless, coding and components practices shall enable quick adoption and migration activities.
> If such flexibility is not desired, the on-premises box would be merged with the one of the cloud provider.


## Milestone 1 - MVP - BackOffice
This MVP demonstrates that our general idea of the trading platform will operate and also takes plenty of workflow conversations ahead to technical questions. Still, this MVP has several limitations:
1. Clients cannot place orders directly -this has to be done by a back office team member
2. Supplier products needs to manually added by a back office team member.

--> This is a purely foundation and exploratory milestone and is not public facing (but VPN)

In particular, the first frontend we do will be using a desktop technology, such as WinUi to enable rapid prototyping: the Northwind Backoffice.
![roadmap01](Images/roadmap-01.png)

## Milestone 2 - MVP - Activation
This MVP will add the critical functionality for a market place: placement and observation of orders plus a way to batch import product data. This milestone of the platform could go-live (whilst it has several significant limitations).

**NEW**:
- A new web frontend will be made available on our web app storage
- A web proxy will be created which serves as the sole endpoint of our new client frontend

**CHANGE**:
- The former web facing WPF BackOffice tool will move behind firewalls and will be further used as part of **rapid prototyping** (of new functions)

**OPTION**:
- Our on premises API could move to the cloud (in form of an Azure App Service) (together with the primary data store)
![roadmap02](Images/roadmap-02.png)

## Milestone 3
![roadmap04](Images/roadmap-03.png)

## Milestone 4 - Polishing
![roadmap04](Images/roadmap-04.png)

## Milestone 5 - Performance and Scaling

# Components
The components of this show case will appear over time (never forget that this is a private project). An overview is provided [here](https://github.com/Manthazar/Denobrium.Northwind/wiki/Component-Overview)
