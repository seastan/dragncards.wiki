JSON documentation

The JSON files contain all the information about the game, apart from the cards themselves. It is also called the "Game Definition". I have chosen the JSON format because it is easy for humans to read and edit by hand.

Your plugin may consist of one large JSON file containing all the game settings, but I recommend splitting it into multiple files defining different aspects of the game in order to make maintenance easier.

To start, I recommend cloning an existing game definition and modifying it, rather than building once from scratch. An example can be found here: https://github.com/seastan/dragncards-lotrlcg-plugin

### Automation

To add custom automation to your plugin you will need to use DragnLang. Documentation for that can be found in the sidebar.

### [JSON Schema](https://github.com/seastan/dragncards/wiki/JSON-Schema)
