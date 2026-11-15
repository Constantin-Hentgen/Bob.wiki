Bob
=============

Bob is a self-hosted AI running coach you talk to on Telegram [Renamed in v4.0.0, was Running Coach]. He plans your sessions in your own CalDAV calendar, uses your Dreeve training data and the weather, tracks what you eat, and remembers your preferences; he speaks French or English. The [README](https://github.com/Constantin-Hentgen/Bob#readme) covers installation with Docker Compose; this wiki covers everything after that.

### Getting Bob running

* [Compatibility](Compatibility) states which Python version and external services each release needs.
* [Getting Started](Getting-Started) walks through setup mode, your chat ID and the first conversation.
* [Configuration](Configuration) lists every environment variable, with its type and default.
* [Deployment](Deployment) covers Docker Compose and Portainer, updates, backups and what is exposed.

### Using Bob

* [Commands](Commands) lists every Telegram command, its arguments and whether it calls the model.
* [Coaching](Coaching) explains planning, proposals, goals, memory, debriefs, check-ins and the scheduled briefings.
* [Weather Alerts](Weather-Alerts) describes when a session triggers an alert and what the buttons do.
* [Meals and Nutrition](Meals-and-Nutrition) covers `/eat`, the shopping list, the stock, the food log and the nutrient computations.
* [Running Routes](Running-Routes) explains how loops are built, scored and sent as maps and GPX files.

### When something goes wrong

* [Error Messages](Error-Messages) explains each log line and bot message, what causes it and how to fix it.
* [Known Limitations](Known-Limitations) lists what Bob does not do, or does only approximately.

### Internals

* [How It Works](How-It-Works) describes the modules, how a message is handled and the state file.
* [Integrations](Integrations) lists every external service, what it is used for and what is sent to it.
* [Privacy and Safeguards](Privacy-and-Safeguards) lists what stays local and the safeguards built into the code.
* [Contributing](Contributing) covers the dev setup, tests, conventions and releases.
