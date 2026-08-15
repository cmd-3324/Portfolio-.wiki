# Architecture

This page explains the internal architecture of the Portfolio project, including its HTML structure, JavaScript modules, styling system, state management, assets, and external services.

The project uses a deliberately lightweight architecture based entirely on native web technologies.

---

## 1. Architecture Overview

The Portfolio is a static client-side web application.

There is no application server responsible for rendering pages or handling normal requests.

```mermaid
graph TD
    Browser[Web Browser]

    Browser --> HTML[index.html]
    HTML --> CSS[style.css]
    HTML --> I18N[i18n.js]
    HTML --> JS[main.js]

    I18N --> LANG[Language State]
    JS --> THEME[Theme State]
    JS --> SCROLL[Scroll Features]
    JS --> REVEAL[Reveal Animations]
    JS --> FORM[Contact Form]

    FORM --> EMAIL[EmailJS]

    HTML --> ASSETS[assets/]
    ASSETS --> IMAGES[Images]
    ASSETS --> VIDEO[Project Video]
    ASSETS --> RESUME[Resume PDF]