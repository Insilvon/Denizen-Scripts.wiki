# Commands:
## Key Command: /character, /c
### Subcommands:
**/c** - Open the Character Menu

**/c reset** - Wipe all data for all characters.

**/c help** - Show the in-game help menu.

**/c create \<CharacterFullName\>** - Create a new character with the given name.

**/c nick \<CharacterDisplayName\>** - Change your current nickname.

**/c remove \<ID\>** - Remove one specific character.

**/c desc set \<text\>** - Clears and sets your new description for your character.

**/c desc add \<text\>** - Appends the text to the end of your current description. 

**/c desc read** - Shows you what your current description is.

**/c skin \<URL\>** - Sets your character's current skin to the given URL.

**/c skin add \<URL\>** - Adds the skin to your character's 'closet'. 

**/c skin view** - Shows you all skins for this character.

# Code Tags:

**\<proc[GetCharacterName].context[\<player\>]\>** - Gets the true name of the character. Used for most systems.

**\<proc[GetCharacterYAML].context[\<player\>|\<key\>]\>** - Fetches specific details about the character from the files.