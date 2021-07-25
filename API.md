Hier ist die API:
Meine Utils Class enthält alle wichtigen Methoden und kann als API Class gewertet werden!
Um die API nutzen zu können muss man nur das hier in seinen Code einfügen:
`Utils.getInstance()`
oder als Variable deklarieren:\n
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