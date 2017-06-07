## This functionality is no longer in the mod!
**Starbound 1.3 removed the ability to read and write to the `starbound.config` file. This makes it quite tricky to manage your key and encryption options.**  
**I never really heard of anyone using this feature anyways, so consider more of a little experiment I once did 😄.**

---

Certain data on the stored outfit item can be encrypted, to prevent other players from stealing the stored items while you're holding them.

This does come with two setbacks.

* You can not share encrypted stored outfit items with other players that use the mod. You'll still have to share the items one by one.
* When the item name or directives are encrypted, the inventory icon will not show the actual outfit.

## Protected data
For each item in your stored outfit, the following item data can be encrypted:
* Name (item identifier)*.
* Description (information in tooltip)*.
* Short description (visual item name)*.
* Directives (recolor or drawable data)*.

<i>*Not encrypted by default.</i>

After your first use, together with the key being generated, a configuration will be added to your `starbound.config`. You may edit the `true` and `false` values to set encryption for the different item parameters. Encrypting more data causes outfits to load with a small delay.

Note that this will only affect newly generated outfit items. Old outfit items can still be loaded (assuming you have the right encryption key).

```json
"storedOutfits": {
  "encrypt": {
    "name": false,
    "description": false,
    "directives": false,
    "shortdescription": false
  }
}
```
## RC4
RC4 (Arcfour) is used to encrypt and decrypt the above described data. It's not as secure as other alternatives, so feel free to show me a pure Lua encryption library that's more secure! It should at least take hours upon days for people to crack, which people probably won't even bother putting the effort in.

### Encryption key
On your first use, an encryption key will be generated automatically. This key will be stored in your `starbound.config`, under the name `storedOutfitsKey`.

Do **not** share this key with anyone! If you have to share your `starbound.config` (for some inexplicable reason), make sure you hide the key!

**If you lose or change this key, note that you will not have access to the contents of any outfit items you already own.**

## Base64
Base64 is used to encode and decode the encrypted data. This is done to prevent corrupting your character; Utf8 doesn't handle the encrypted data well.