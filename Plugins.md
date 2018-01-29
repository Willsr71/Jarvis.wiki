Creating Plugins
================
You need a base class that extends Module.class and a plugin.json file

Module Class
------------
```java
public class ExampleModule extends Module {

  // Called when the plugin is first loaded
  // Used for setting required permissions, registering event handlers, and registering commands
  public void initialize() {
    // Sets the permissions that the plugin needs, this is used to aggregate permissions for invite links
    setNeededPermissions(
      Permission.MESSAGE_READ,
      Permission.MESSAGE_WRITE
    );

    // Sets whether the plugin should be enabled by default for new guilds
    setDefaultEnabled(false);

    // Register our event handler
    registerEventHandler(new ExampleEventHandler(this));

    // Register our command and what it should be called with
    registerCommand("example", new ExampleCommand(this));
  }

  // Called after the database is initialized and discord is connected
  public void finishStartup() {

  }

  // Called when the plugin is about to be stopped or unloaded
  public void stop() {

  }

  // Called when Jarvis is reloaded
  public void reload() {

  }
}
```

plugin.json
-----------
```json
{
  "name": "ExamplePlugin",
  "main": "com.example.plugin",
  "version": "1.0",
  "description": "An Example Plugin",
  "author": "Me",
  "website": "https://example.com"
}
```