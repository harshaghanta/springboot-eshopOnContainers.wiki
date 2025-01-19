This page covers the exploration of the eShopOnContainers application and assumes you've already:

- Setup your development system for [Windows](Windows-setup) or [Mac](Mac-setup), at least up to the point of running eShopOnContainers from the CLI.

> **CONTENT**

- [SPA Web app](#spa-web-app)
- [Swagger UI - REST API microservices - Catalog](#swagger-ui---rest-api-microservices---catalog)
- [All applications and microservices](#all-applications-and-microservices)

## SPA Web app

While having the containers running, open a browser and type `http://host.docker.internal:8080/` and hit enter.
You should see the SPA application like in the following screenshot:

![image](https://github.com/user-attachments/assets/c01499e3-e068-463e-b885-c14ef7b300ea)

### Authenticating and creating an order

When you try the SPA application by using the url <http://host.docker.internal:8080>, you'll be able to test the home page which is also the catalog page. But if you want to add products to the basket you need to login first at the login page which is handled by keycloak.
The credentials for login are:

- User: **alice@gmail.com**
- Password: **Pass@word**

Below you can see the login page to provide those credentials from the MVC application.

![image](https://github.com/user-attachments/assets/3cc2b462-2ddd-4a4b-8401-38189e5ae903)

## Swagger UI - REST API microservices - Catalog

While having the containers running, open a browser and type `http://host.docker.internal:8081/catalog-api/swagger-ui/index.html` and hit enter.
You should see the Swagger UI page for that microservice that allows you to test the Web API, like in the following screenshot:

![image](https://github.com/user-attachments/assets/cf75d5bc-6be3-4fcb-ba00-d797756bbfb4)

To explore the Swagger UI:

1. Click on the `/api/v1/Catalog/items` endpoint
2. Click on the `Try it out` button
3. Click on the blue `Execute` button

The you should see a view similar to the following, where you can see the JSON returned from the API:

![image](https://github.com/user-attachments/assets/f21edc0f-e8f8-423a-99de-168342bcbd65)

## All applications and microservices

Once the containers are deployed, you should be able to access any of the services in the following URLs or connection string, from your dev machine:

- Web apps
  - Web SPA: <http://host.docker.internal:8080>
- Microservices
  - Catalog microservice: <http://host.docker.internal:8081/catalog-api> (Not secured)
  - Ordering microservice: <http://host.docker.internal:8082> (Requires login)
  - Basket microservice: <http://host.docker.internal:8083> (Requires login)
  - KeyCloak: <http://host.docker.internal:8095> (Requires login)
- Infrastructure
  - SQL Server (connect with [SSMS](https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms) to `tcp:host.docker.internal,9133` with `User Id=sa;Password=Pass@word;` and explore databases:
    - Catalog: `CatalogDB`
    - Ordering: `Microsoft.eShopOnContainers.Services.OrderDB`
  - Redis (Basket data): install and run [redis-commander](https://www.npmjs.com/package/redis-commander) and explore in <http://host.docker.internal:6039/>
  - RabbitMQ (Queue management): <http://host.docker.internal:15672/)/> (login with username=guest, password=guest)




