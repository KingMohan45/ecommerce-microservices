# Ecommerce Microservices Hybrid Project

This project is built in the current workspace at `/Users/ramyamohan/Documents/Apps/EcommerceApplication`.

## Services included

- .NET services:
  - `dotnet-notification-service`
  - `dotnet-payment-service`
- Quarkus services:
  - `quarkus-auth-service`
  - `quarkus-product-service`
  - `quarkus-cart-service`
  - `quarkus-order-service`

Each service includes an Azure API Management definition and an AKS deployment manifest under `infra/`.

## Quick start

1. Install Java 21 and Maven if needed.
2. Build the .NET services in their folders with `dotnet build`.
3. Build the Quarkus services with `mvn package` in each `quarkus-*` folder.
4. Run `docker compose up --build` from the repository root.

## Notes

- The project now contains a hybrid Quarkus/.NET ecommerce microservice layout in the current workspace.
- Notification and payment functionality is implemented as .NET minimal APIs with Swagger endpoints.
- Azure Event Grid integration is wired into the notification service entry points.
