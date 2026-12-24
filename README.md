# Magic Wood | Interactive 3D Furniture Website

Magic Wood connects a furniture storefront with a browser-based room planner. Shoppers can explore the catalogue, compare product options and see how furniture fits in a room. Staff can manage the catalogue and order workflows from a separate administration area.

## Product capabilities

| Area | Implemented capability |
| --- | --- |
| Storefront | Product catalogue, filtering, product detail pages, configurable options and responsive navigation |
| Commerce | Customer accounts, cart, enquiries and order tracking |
| 3D planning | Interactive room and home planning, procedural furniture previews and switchable camera views |
| Furniture customization | Furniture and wardrobe design workflows for dimensions, finishes and configuration |
| Administration | Catalogue and content management, reporting and staff permissions |

The demonstration uses an isolated application with sample catalogue records. The public capture focuses on the website and its planner. Uploaded product models, product photography, mascot art and unverified typefaces are excluded.

## Architecture and development

The application uses Laravel, PHP, Blade, JavaScript, Three.js/WebGL and a relational database. The browser renders the interactive room while Laravel handles the storefront and its administrative workflows. [Architecture](architecture.md) · [Verification](TESTING.md) · [Attribution](ATTRIBUTION.md)

Aya Abu Sharkh contributed product design, full-stack implementation and interactive visualization, with AI-assisted development. This case study documents the product while the commercial application source stays private.

## Local website demonstration

[Watch the website walkthrough](assets/website-walkthrough.mp4) for the interactive room planner’s camera change. The desktop and mobile captures below show the storefront. The capture uses synthetic catalogue records. Unverified images and uploaded models were blocked during recording, so some catalogue art is absent.

![Perspective view of the interactive room planner](assets/room-perspective.png)

| Storefront | Mobile storefront |
| --- | --- |
| ![Catalogue and filters on desktop](assets/catalogue.png) | ![Responsive catalogue and filters](assets/mobile-catalogue.png) |

![Top-down view selected in the planner](assets/room-top-view.png)
