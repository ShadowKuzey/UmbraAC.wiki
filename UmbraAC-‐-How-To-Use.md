**UmbraAC Wiki**
Welcome to the offical wiki for **UmbraAC**! This guide will help you install, configure, and get the most out of your anti-cheat

**Installation**
1. Download the latest **UmbraAC-x.x.x.jar** from the **Versions** tab.
2. Drop the .jar file into your server's plugins/ folder.
3. Restart or Start your server.
4. The plugin will generate a config.yml file inside plugins/UmbraAC/ .

Note: **UmbraAC** requires **Java 21 and a Paper or Spigot** server. (1.21.11 or 26.2).

**Commands**
/umbra reload : Reloads the configuration file. Only for umbra.admin.
/ac reload : Alias for /umbra reload. Only for umbra.admin.

Note: umbra.admin is grants access to admin commands and chat alerts. (Defaults to OP)

**Configuration (config.yml)**
You can fully customize every check to fit your server's needs.

**Interactive Alerts (How it works)**
When a player is flagged, UmbraAC does not automatically ban them (preventing false positives). Instead, it sends a special alert to all online staff members (players with umbra.admin permission).

The alert includes:
- The cheater's name.
- The check that was triggered
- Detailed information (e.g., distance, angle).
- A **[BAN]** button: Click it in chat to instantly execute /ban <player> <reason> .

**FAQ**

Q: Does this plugin work in 1.8?
A: No, UmbraAC is built for modern Minecraft versions (1.21.11 and 26.2). But we working for other versions.

Q: Why is the language in chat Turkish?
A: The original developer is Turkish. We are working on an English localization for a future update (v1.1) Edit: v1.1 is published!.

Q: Can I use this on Aternos?
A: Aternos does not allow custom plugin .jar uploads. You will need a paid host (like exaroton) or a local server to use this plugin.

Thats All!