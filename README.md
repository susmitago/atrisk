# atrisk

A student project for tracking assets, threats, and risk treatment.

## Follow a request

Start with the [route table](conf/routes) to find the controller for a page.
The [home controller](app/controllers/HomeController.java) handles the entry point.

| Workflow | Controller | Data model |
| --- | --- | --- |
| Primary assets | [PrimaryAssetController](app/controllers/PrimaryAssetController.java) | [PrimaryAsset](app/models/PrimaryAsset.java) |
| Supporting assets | [SupportingAssetController](app/controllers/SupportingAssetController.java) | [SupportingAsset](app/models/SupportingAsset.java) |
| Risk assessment | [RiskController](app/controllers/RiskController.java) | [Risk](app/models/Risk.java), [Threat](app/models/Threat.java), [Control](app/models/Control.java) |

For changes to the assessment screens, compare the [threat view](app/views/RiskController/threat.html)
and the [treatment view](app/views/RiskController/treatment.html).
Localized labels live in [conf/messages.ru](conf/messages.ru).

## Project configuration

Check the [dependency manifest](conf/dependencies.yml) before setting up the
project. Keep local credentials and any real assessment data out of commits.
