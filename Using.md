[Quick Usage](#Quick%20Usage)  
[Categories](#Categories)  
[Annotations](#Annotations)  
[Multiplayer Syncing](#Multiplayer%20Syncing)  
[Multiple Config Pages](#Multiple%20Config%20Pages)

# Quick Usage

- Create an empty non-static class somewhere in your project. We will be using this later.
- Create an instantiated `public static final` field for your first config screen and annotate it with `@GConfig`, make sure the field's type is the class you just created. Do not put it inside your newly made class. (e.g. `public static final ExampleConfigClass config = new ExampleConfigClass()`)
- Fill out the required `value` and `visibleName` parameters on the [annotation](#Annotations). Value is the name of your config file. (e.g. `@GConfig(value = "config", visibleName = "My Config GUI")`)
- Go into your `fabric.mod.json` and add the snippet below inside your `entrypoints` section:
```
"gcapi": [
  "<path.to.the.class.containing.the.field.here>"
]
```
- Now let's go back to the empty class you made earlier.
- Create some fields with the type you want ([Valid Types](Types.md)) and annotate them with `@ConfigName`, filling out the value parameter with what you'd like the user to see your option called in the config GUI. (e.g. `@ConfigName("My Config Field") public String myField = ""`)
- Done! You can use the field in your code, GCAPI will handle loading and syncing logic for you.

# Categories
To make a category, you will need to:
- Create a class that will represent your category and fill it with fields like normal, including the required [annotations](#Annotations).
- In the class where you want the category, add a `@ConfigCategory` annotation, and fill out the required value parameter.
- Done! You can have categories inside of categories if you so wish too.

# Annotations
| Annotation | Description | Required |
| -----------| ----------- | -------- |
| @ConfigName | Holds the name of a config entry. | <ul><li>- [x] test</li></ul> |

# Multiplayer Syncing
Just add `@MultiplayerSynced` to the field or categories you want synced with the server.

# Multiple Config Pages
Just add another `@GConfig` field, and if it's in a different class from the first one, add it's class to the `entrypoints` section in `fabric.mod.json` too.