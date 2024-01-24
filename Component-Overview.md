> [!NOTE]
> Since this is a private illustration, outlined components will appear in the repository over time, i.e. in their respective milestones.

# The Vision 
The targetted vision is aiming milestone 3 which represents a solid position between investment and value. 
![roadmap03](Images/roadmap-03.png)

Out from above vision, the following applications should be called out:
- **Northwind API**: Hosted on premises, it provides an API for held data and supported operative and supplementary processes
- **Northwind Backoffice** v1: A UWP based intranet application serving as a quick prototyping tool for all API functions and visualizations above. We will explore here WinUI3 as well
- Northwind BackOffice v2: Replaces v1 by migrating functions to a modern web app technology such as React.
- Northwind Proxy: Hosted on Azure (Azure Function) as a reverse proxy, it will serve as a proxy to enabled endpoints of the on-premises API.
- Northwind WebShop: A simple web shop for products of Northwind with some limited APIs for our suppliers
- Northwind Compute: A component performing ad-hoc and scheduled compute operations to prepare report data
- Northwind Mobile: A cross platform mobile app which eases the usage of our trading platform on mobile devices (for clients only)

# Component Details
![northwind-trades-components.png](https://github.com/Manthazar/Denobrium.Northwind/blob/main/Docs/northwind-trades-components.png)

## Northwind API
[![Backend WebApi (.NET)](https://github.com/Manthazar/Denobrium.Northwind/actions/workflows/backend.yml/badge.svg)](https://github.com/Manthazar/Denobrium.Northwind/actions/workflows/backend.yml)

The Northwind API is the heart of the platform. It is represented by one or multiple instances of a REST based API. Whilest the core development is performed in .NET WEBAPI, the core code is done in such a way that it can also run as an Azure Function or Service Fabric service or whatever your .NET liking is. The list of available use cases is [here](/Docs/api-use-cases.md).
The API will switch between data stores, such as Sql Server and Mongodb (respective CosmosDB) based on the need and fit for use.

More information can be found on its own [wiki](https://github.com/Manthazar/Denobrium.Northwind/wiki/Northwind-API).

## Northwind Backoffice
[![Northwind Backoffice (UWP)](https://github.com/Manthazar/Denobrium.Northwind/actions/workflows/dotnet-desktop.yml/badge.svg)](https://github.com/Manthazar/Denobrium.Northwind/actions/workflows/dotnet-desktop.yml)
![image](https://github.com/Manthazar/Denobrium.Northwind/assets/76886475/7201a66b-91c8-46fa-a799-136f40ef9f7d)

The Northwind Backoffice is the Swiss Army knife for employees to oversee and operate the companie's core business. It will materialize in a number of ways, starting as a desktop app then evolving to a web app (you may ask for the _why_ ;)).
Since the desktop serves as an exploratory RAD tool, no automated testing will be done here. The production version though should be supported with some test automation framework.


> [!NOTE]
> Images not provided by the default within Microsoft's data set are most likely **AI generated** via [Stable Diffusion](https://github.com/Stability-AI/StableDiffusion)

## Northwind Gateway/ Web Proxy
The Northwind Gateway is the keyhole of Northwind data and action to the public. In the role of proxy it will enable certain activities to be forwarded to the API (the API is not exposed to the public). In this show-case we aim the gateway being hosted on Azure representing a bridge to our (primitive) on-premise server.

## Northwind Webshop
Rather self-explaining. the web shop for customers of Northwind. If Angular would not be a thing, we would likely select an existing web-shop application and integrate it with our own backend.
