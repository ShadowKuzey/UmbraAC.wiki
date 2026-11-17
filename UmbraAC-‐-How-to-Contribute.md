📖 Page 2: Developer Guide (How to Contribute)

Want to add a new check to UmbraAC or fix a bug? This guide will help you understand the project structure and how to contribute.
🛠️ Prerequisites (Gereksinimler)

    Java 21 (JDK)

    IntelliJ IDEA (or your preferred IDE)

    Gradle (The project includes a Gradle wrapper, so no manual install is needed)

    Basic knowledge of Java and the Bukkit/Paper API.

📁 Project Structure

UmbraAC uses a modular architecture. Every check is its own separate package under dev.umbra.ac.checks.
text

src/main/java/dev/umbra/ac/
├── UmbraAC.java          (Main plugin class)
├── AlertManager.java     (Handles staff notifications)
├── checks/               
│   ├── fly/              (Fly check logic)
│   ├── reach/            (Reach check logic)
│   ├── killaura/         (KillAura check logic)
│   └── ...               (Other checks)

🧩 How to Add a New Check

If you want to add a new check (e.g., FastPlace), follow these steps:

    Create the Package: Create a new package under checks (e.g., dev.umbra.ac.checks.fastplace).

    Create a Manager: Create a FastPlaceManager.java. This class will read the settings from config.yml (e.g., fastplace.enabled).

    Create a Listener: Create a FastPlaceListener.java implementing Listener. Use @EventHandler to listen for the relevant Bukkit event (e.g., BlockPlaceEvent).

    Add the Logic: Inside the listener, write your detection logic. If a player violates the check, call the central AlertManager:
    java

    plugin.getAlertManager().sendAlert(player, "FastPlace", "Placed blocks too quickly.");

    Register the Check: Open UmbraAC.java and register your listener in the onEnable() method:
    java

    fastPlaceManager = new FastPlaceManager(this);
    getServer().getPluginManager().registerEvents(new FastPlaceListener(this, fastPlaceManager), this);

    Update config.yml: Add the default settings for your new check in src/main/resources/config.yml.

📝 Code Style & Guidelines

    Keep your classes clean and well-commented.

    Never ban players automatically. Always use the AlertManager to notify staff.

    Make sure to test your check in a local Paper server before submitting a Pull Request.

🚀 Building the Plugin

To build the plugin from source, open your terminal in the project root and run:
bash

./gradlew build

The compiled .jar file will be located in build/libs/.
