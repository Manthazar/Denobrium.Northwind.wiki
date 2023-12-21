# Vision and Outline
The Northwind API is the heart of the platform. It is represented by one or multiple instances of a REST based API. Whilest the core development is performed in .NET WEBAPI, the core code is done in such a way that it can also run as an Azure Function or Service Fabric service or whatever your .NET liking is. The list of available use cases is [here](/Docs/api-use-cases.md).
The API will switch between data stores, such as Sql Server and Mongodb (respective CosmosDB) based on the need and fit for use.

The key principles we follow here are **Fail Fast, Yagni and DRY**. Fail Fast plays its key role at the API layer where user inputs are validated and sanitized. Validation happens with [FluentValidation](https://docs.fluentvalidation.net/en/latest/). Please note that the process of sanitizing inbound data is more or less limited to removal of trailing or leading spaces (and similar); we **do not ** aim to make sense out of a nonsense request.
Our fundament remains [Clean Code](https://clean-code-developer.com) Grade [White](https://clean-code-developer.com/grades/grade-6-white/), this goes beyond SOLID requires continuous effort.

## Service Design
Our service design is stateless-micro-service, small unit of work -**as small as possible, but as big as necessary**. While fat services have become rare these days, overdoing micro-services (by making them too micro) is something we want to avoid. Also, our micro-services won't call micro-services of our own API. There are two logic layers:
- an API service layer where API specifies are handle (and only those)
- a domain service layer where our business logic is residing

In addition to that, we plan to use only a small set of third party frameworks which are well known and maintained:
- `Entity Framework Core` for data layer interactions
- `AutoMapper` for data mappings
- `FluentValidation` for (inbound) data validation
- `FluentAsserts` for unit and component testing

## Security Considerations
DevOpsSec defines that we take security needs into our workbook from the beginning of our development and design process. In respect to our API design the following practices are deemed to be important:
1. 🕵️‍♀️ Authentication  - Verifies the identity of users accessing APIs. We use token based authentication.
2. 🚦 Authorization  - Determines permissions of authenticated users. We use role based authorization (RBAC).
3. 🖍️ Data Redaction  - Obscures sensitive data for protection. Logging will not contain sensitive and only relevant information is exposed over our APIs.
4. 🔒 Encryption  - Encodes data so only authorized parties can decode it. Our server will be providing a (self-signed) certificate to enable client communication encryption
5. ❌ Error Handling  - Manages responses when things go wrong, avoiding revealing sensitive info.
6. 🧹 Input Validation & Data Sanitization  - Checks input data and removes harmful parts. Strings for instance always deserve a special treatment.
7. 📦 Secure Dependencies  - Ensures third-party code is free from vulnerabilities. We include vulnerability checks both on NUGET and NPM packages.
8. ⏳ Token Expiry - Regularly expiring and renewing tokens prevents unauthorized access.
9. 📘 Use of Security Standards and Frameworks  - Guides your API security strategy. We don't develop our own encryptions and we use maintained frameworks only.
10. API Versioning 🔄 - Maintains different versions and branches of your application for seamless updates and deployment audits.

> [!TIP]
> Our security considerations are talking directly or indirectly to the OWASP [top ten](https://owasp.org/www-project-top-ten/) security problems

More on the deployment/ operations side we would

- 👀 Intrusion Detection Systems  - Monitor networks for suspicious activities.
- 🖥️ Logging and Monitoring  - Keeps detailed logs and regularly monitors APIs. Errors for instance should not appear systematically.
- 📝 IP Whitelisting - Permits API access only from trusted IP addresses.
- ⏱️ Rate Limiting - Limit user requests to prevent overload and timing based attacks.
- 📋 Security Headers - Enhances site security against types of attacks like XSS.
- 🔥 Web Application Firewall - Protects your site from HTTP-specific attacks.

## API
The primary API concept which we follow is REST over http. Nonetheless, our API layer is platform agnostic: it should be easy to run the backend server as an ASP.NET WebAPI application or a Service Fabric Service (or an Azure Function) -IT remains quickly evolving and experience shows that too specialized APIs are troublesome over time.

The API specification will be provided on a dedicated wiki page on this site in form of an **OpenAPI** specification. For the time being, the WebAPI's Swagger instance will serve as the reference. Note that we aim to version our API and al

## Data Adaptation
Internal objects/ entities are never exposed directly through the API. That is primarily to stabilize the API contracts and also have control about what exactly required to be _public_. The tool we use for conversions is [AutoMapper](https://automapper.org). That is not so much because of auto-mapping, but more because of control: when well configured, `AutoMapper` will 
- inform us when we missed a property to map or our map makes little sense. this is a great helper to ensure that our mappings are up to date.
- enable transitive mappings; keep the number of mapping code at the minimum

> [!TIP]
> While `AutoMapper` nicely fits into our toolkit it is noteable that it is not a fast mapping tool. For most use cases, the difference is not observable, but if we were to map tens of thousand of objects, we may want to opt-out.

## Data Access
The data layer is represented by Entity Framework Core and we work with Entity Framework Core Migrations to manage schema changes. For bulk operations though (where EF is known to be utterly slow) alternative toolkits are used. EF Core is wrapped into a repository pattern -primarily in anticipation to an alternative data source (which may not be EF core at all).
> [!NOTE]
> Using the repository pattern with Entity Framework brings sooner or later hidden complexity. That is because a repository is typically targeting a single type, but a `dbcontext` may/ will hold other entities. Than can be particularly a problem when changes are saved: saving an 'order' (through the order repository) may also save 'order details' just because they are in the same `dbcontext`.

## Testing
Testing will be done partially on unit level, but will focus on component level. We will also explore integration testing under the umbrella of ms-test. There will be a test-system will allows **short ** triple AAA unit test -regardless of data requirements (this will be achieved by the builder pattern). The test engine itself will remain `mstest`, but it could well be `Nunit` (if someone wanted to). To make the tests more naturally readable, we will be using [FluentAssertions](https://github.com/fluentassertions/fluentassertions).

The data store will be represented by SqLite during test runs. This may lead to issues when `SqlServer` specific functions are used by our API -our desire however is to be able to work with a range of sql based servers and versions -hence business logic should remain in the backend code base rather than the sql server.