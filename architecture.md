# System architecture

Logical component view based on the local implementation and project documentation.

```mermaid
flowchart LR
    Customer --> Website[Storefront and product catalogue]
    Website --> Config[3D configurator and planners]
    Website --> API[Laravel application]
    Config --> API
    Owner --> Admin[Owner CMS]
    Admin --> API
    API --> DB[(Catalogue and order data)]
```
