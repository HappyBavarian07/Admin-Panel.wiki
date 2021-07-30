# Implementing the API
Nicht vergessen in der plugin.yml "Admin-Panel" als Softdepend oder depend hinzuzufügen.
Man kann es leider gerade nur als Jar Library hinzufügen. Maven und Gradle werden in nächster Zeit gepacht
## Maven (it does not work at all)
```yaml
<repository>
  <id>sonatype</id>
  <url>https://oss.sonatype.org/content/groups/public/</url>
</repository>
... 
<dependency>
  <groupId>io.github.happybavarian07</groupId>
  <artifactId>Admin-Panel</artifactId>
  <version>VERSION</version>
</dependency>
```
## Gradle (it does not work at all)
```yaml
dependencies {
    implementation 'io.github.happybavarian07:Admin-Panel:1.2.3'
}
```
(Sehe: [![Maven Central](https://img.shields.io/maven-central/v/io.github.happybavarian07/Admin-Panel.svg?label=Maven%20Central)](https://search.maven.org/search?q=g:%22io.github.happybavarian07%22%20AND%20a:%22Admin-Panel%22) für mehr Infos)





## Utils
Meine Utils Class enthält alle wichtigen Methoden und kann als API Class gewertet werden!
Um die API nutzen zu können muss man nur das hier in seinen Code einfügen:
`Utils.getInstance()`
oder als Variable deklarieren:
`private Utils utils = Utils.getInstance()`

Die ganzen Methoden sind auch in der Klasse als Java Doc erklärt!

Methoden:
1. `(utils.chat(String s)`:
Sie replaced alle Chat Color Codes (&) mit denen des Servers...!

2. `createItem(Inventory inv, String materialString, int amount, int invSlot, String displayName, String... loreString)`:
Mit den Parametern erstellt es ein Item und setzt es gleich in den angegebenen Slot im angegebenen Inventory ein...!

3. `createItemByte(Inventory inv, String materialString, int byteId, int amount, int invSlot, String displayName, String... loreString)`:
Mit den Parametern erstellt es ein Item mit einem Byte und setzt es gleich in den angegebenen Slot im angegebenen Inventory ein...!

4. `buildItem(Material material, String displayname, int amount, String... lore)`:
Erstellt ein Item...!

5. `ban(final Player p, final String target, final String reason, final String sourcename)`:
Bannt einen Spieler...!

6. `unban(Player Player, String target)`:
Enbannt einen Spieler...!

7. `kick(final Player p, final String target, final String reason, final String sourcename)`:
Kicked einen Spieler...!

8. `serverStop(Player p, int time, int time2)`:
Stoppt den Server...!

9. `serverReload(Player p, int time)`:
Reloaded den Server...!

10. `replacePlaceHolders(Player player, String message, String prefix)`:
Replaced alle PlaceHolders von PlaceHolderAPI, alle alternativen Farb Codes (&) und %prefix% mit Parameter prefix

11. `clearChat(int lines, boolean showplayername, Player player)`:
leert den Chat!

***

Alle Events sollte man canceln können!
Um die Events zu verwenden muss man nur einen neunen Listener mit dem Event machen!
# Custom Events:
## General
### AdminPanelOpenEvent
Wird getriggert wenn jemand das Admin Panel öffnet und sendet ihm eine Message (man kann sie umsetzen mit setMessage(String message)
### AdminPanelOpenForOtherEvent
Wird getriggert wenn jemand das Admin Panel öffnet für jemand anderen und sendet ihm und dem anderen eine Message (man kann sie umsetzen mit setMessageToPlayer/ToTarget(String message)
## Player
### SelectPlayerEvent
Wird getriggert wenn jemand einen Spieler im Player Manager auswählt und übergibt den Spieler der angeklickt hat und den ausgewählten
### GiveEffectToPlayerEvent (under development)
Wird getriggert wenn ein Spieler einem anderen einen Effect über den Player Manager gibt
### PlayerBanEvent
Wird getriggert wenn jemand einen Spieler bannt über den Player Manager
### PlayerUnBanEvent
Wird getriggert wenn jemand einen Spieler unbannt über den Player Manager
### PlayerKickEvent
Wird getriggert wenn jemand einen Spieler kickt über den Player Manager
### SpawnMobOnPlayerEvent (under development)
Wird getriggert wenn jemand Mobs bei einem Spieler spawnt (über den Player Manager)
### MoneyGiveEvent
Wird getriggert wenn jemand einem Spieler Geld gibt (Vault required)
### MoneyTakeEvent
Wird getriggert wenn jemand einem Spieler Geld wegnimmt (Vault required)
## Plugins
### PluginDisableEvent
Wird getriggert wenn ein Plugin (über den Plugin Manager) disabled wird
### PluginEnableEvent
Wird getriggert wenn ein Plugin enabledwird
### PluginRestartEvent
Wird getriggert wenn ein Plugin restartet wird
## World
### MenuGameruleChangeEvent
Wird getriggert sobald eine Gamerule über das World Menu geändert wird
### GlobalPVPToggleEvent
Wird getriggert sobald Global PVP an oder aus geschaltet wird
## Server
### MaintenanceModeToggleEvent
Wird getriggert wenn der Maintenance Mode aktiviert oder deaktiviert wird
### KickAllPlayersEvent
Wird getriggert wenn alle Spieler gekickt werden
### ClearChatEvent
Wird getriggert wenn der Chat gecleared wird
### MuteChatEvent
Wird getriggert wenn der Chat gemuted/geunmuted wird
## Troll
### TrollTNTSpawnEvent
Wird getriggert wenn ein Troll TNT gespawnt wird
### VillagerSoundsToggleEvent
Wird getriggert wenn Villager Sounds getoggled werden
### BlockBreakPreventEvent
Wird getriggert wenn Block Break Prevent getoggled werden
### PlayerChatMuteEvent
Wird getriggert wenn ein Spieler im Chat gemuted wird
### PlayerChatUnMuteEvent
Wird getriggert wenn ein Spieler im Chat geunmuted wird
### MobDupeOnKillEvent (under development)
Wird getriggert wenn MobDupe On Kill für einen Spieler angeschaltet wird
### PlayerKickBecauseErrorEvent
Wird getriggert wenn ein Spieler gekickt wird wegen Error (gibt den Error mit an)
### PlayerFakeOpEvent
Wird getriggert wenn ein Spieler fake opped wird
### PlayerFakeDeopEvent
Wird getriggert wenn ein Spieler fake deopped wird