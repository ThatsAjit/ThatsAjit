# Hi, I'm Ajit 👋

QA Automation Engineer. This profile is a portfolio of test automation frameworks, one repository
per framework and business domain, every one of them BDD (Gherkin features, Page Objects or API
service classes, per-scenario context injection) with a GitHub Actions workflow that runs the suite
on every push.

**Portfolio site:** [thatsajit.github.io](https://thatsajit.github.io) groups all of this as a project
gallery: [All Projects](https://thatsajit.github.io/#all) · [Web Testing](https://thatsajit.github.io/#ui) ·
[API Testing](https://thatsajit.github.io/#api), with per-framework tabs, a domain filter and live CI badges.

**Umbrella repositories** (every framework merged in with `git subtree`, history kept, one CI matrix per repo):
[web-testing-portfolio](https://github.com/ThatsAjit/web-testing-portfolio) (16 UI frameworks) ·
[api-testing-portfolio](https://github.com/ThatsAjit/api-testing-portfolio) (8 API frameworks).

**AI-assisted frameworks** (Claude via the Anthropic SDKs, each with a heuristic offline mode so CI stays green without an API key):
[ai-assisted-selenium-java](https://github.com/ThatsAjit/ai-assisted-selenium-java) (self-healing locators, failure triage, scenario drafting) ·
[ai-assisted-playwright-dotnet](https://github.com/ThatsAjit/ai-assisted-playwright-dotnet) (same, on Playwright + C#) ·
[ai-assisted-restassured-java](https://github.com/ThatsAjit/ai-assisted-restassured-java) (self-healing response field paths, triage from the HTTP transcript, drafting). The drug-management and OTT rows below carry the same AI layer in all three frameworks and run against two demo apps built for this portfolio ([MedStock Pharmacy](https://thatsajit.github.io/demo/pharmacy/), [StreamBox](https://thatsajit.github.io/demo/ott/)) and the public openFDA and TVMaze APIs.

Three frameworks, ten domains, 30 domain repositories (plus the three AI-assisted reference frameworks and two umbrella repositories):

| Domain | Selenium + Java (Cucumber) | Playwright + C# (Reqnroll) | REST Assured + Java (Cucumber) |
|---|---|---|---|
| E-commerce | [ecommerce-selenium-java](https://github.com/ThatsAjit/ecommerce-selenium-java) | [ecommerce-playwright-dotnet](https://github.com/ThatsAjit/ecommerce-playwright-dotnet) | [ecommerce-restassured-java](https://github.com/ThatsAjit/ecommerce-restassured-java) |
| Banking | [banking-selenium-java](https://github.com/ThatsAjit/banking-selenium-java) | [banking-playwright-dotnet](https://github.com/ThatsAjit/banking-playwright-dotnet) | [banking-restassured-java](https://github.com/ThatsAjit/banking-restassured-java) |
| Healthcare | [health-selenium-java](https://github.com/ThatsAjit/health-selenium-java) | [health-playwright-dotnet](https://github.com/ThatsAjit/health-playwright-dotnet) | [health-restassured-java](https://github.com/ThatsAjit/health-restassured-java) |
| Logistics | [logistics-selenium-java](https://github.com/ThatsAjit/logistics-selenium-java) | [logistics-playwright-dotnet](https://github.com/ThatsAjit/logistics-playwright-dotnet) | [logistics-restassured-java](https://github.com/ThatsAjit/logistics-restassured-java) |
| Insurance | [insurance-selenium-java](https://github.com/ThatsAjit/insurance-selenium-java) | [insurance-playwright-dotnet](https://github.com/ThatsAjit/insurance-playwright-dotnet) | [insurance-restassured-java](https://github.com/ThatsAjit/insurance-restassured-java) |
| Enterprise / CRM | [enterprise-selenium-java](https://github.com/ThatsAjit/enterprise-selenium-java) | [enterprise-playwright-dotnet](https://github.com/ThatsAjit/enterprise-playwright-dotnet) | [enterprise-restassured-java](https://github.com/ThatsAjit/enterprise-restassured-java) |
| Mobile services | [mobile-selenium-java](https://github.com/ThatsAjit/mobile-selenium-java) | [mobile-playwright-dotnet](https://github.com/ThatsAjit/mobile-playwright-dotnet) | [mobile-restassured-java](https://github.com/ThatsAjit/mobile-restassured-java) |
| Reservation systems | [reservation-selenium-java](https://github.com/ThatsAjit/reservation-selenium-java) | [reservation-playwright-dotnet](https://github.com/ThatsAjit/reservation-playwright-dotnet) | [reservation-restassured-java](https://github.com/ThatsAjit/reservation-restassured-java) |
| Drug management (AI-assisted, MedStock Pharmacy demo / openFDA) | [drug-management-selenium-java](https://github.com/ThatsAjit/drug-management-selenium-java) | [drug-management-playwright-dotnet](https://github.com/ThatsAjit/drug-management-playwright-dotnet) | [drug-management-restassured-java](https://github.com/ThatsAjit/drug-management-restassured-java) |
| OTT platforms (AI-assisted, StreamBox demo / TVMaze) | [ott-selenium-java](https://github.com/ThatsAjit/ott-selenium-java) | [ott-playwright-dotnet](https://github.com/ThatsAjit/ott-playwright-dotnet) | [ott-restassured-java](https://github.com/ThatsAjit/ott-restassured-java) |

Browse by framework: [selenium-java](https://github.com/ThatsAjit?tab=repositories&q=topic%3Aselenium-java) ·
[playwright-dotnet](https://github.com/ThatsAjit?tab=repositories&q=topic%3Aplaywright-dotnet) ·
[rest-assured](https://github.com/ThatsAjit?tab=repositories&q=topic%3Arest-assured)

## What is in each repository

**Web UI (Selenium + Java, Playwright + C#)**: Page Object Model, Gherkin scenarios against public
demo sites, screenshots on failure (plus Playwright traces), headless Chrome in CI. The mobile
repositories run the same store under phone emulation (Chrome mobile emulation, Playwright device
descriptors).

**API (REST Assured + Java)**: service classes per resource, JSON schema validation, auth flows
(token, JWT bearer, session cookie with CSRF), the HTTP transcript attached to every scenario.
Domains with a public demo API (reservation, e-commerce, enterprise) run against it; the others
ship an embedded WireMock stub with scenario states and response templating, so the suite is
self-contained and can be pointed at a real deployment through configuration.

Stack: Selenium 4 · Playwright · REST Assured 5 · Cucumber-JVM 7 · Reqnroll 2 · TestNG · NUnit ·
WireMock 3 · Maven · .NET 8 · GitHub Actions.
