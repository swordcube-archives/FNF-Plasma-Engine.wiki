# Making a New Character

Filepath:
```
assets/your-mod/characters/your-character
- script.hx
- icons.png
- spritesheet.png
- spritesheet.xml
```

## Script Information
| Variable Name  | Variable Type | Default Set | Description  |
| ------------- | ------------- | ------------- | ------------- |
| curCharacter  | String  | bf  | The name of your Character.  |
| deathCharacter | String | bf-dead | The name of the Character you want to see when you die. |
| healthIcon  | String | face | The icon, should be named your Character.  |
| isLikeGF | Bool | false | If the Character acts as how the girlfriend does. |
| canDance | Bool | true | If the Character dances. |
| isPlayer | Bool | false | If the Character is a player.  |
| singDuration | Float | 4 | How long the Character sings before returning to their idle animation. |
| animTimer | Float | 0 | idk lmao |
| holdTimer | Float | 0.0 | idk lmao |
| specialAnim | Bool | false | idk lmao |
| debugMode | Bool  | false | idk lmao |
| cameraPosition | FlxPoint | idk lmao | idk lmao |
| positionOffset | FlxPoint | idk lmao | idk lmao |
| ogPosition | FlxPoint | idk lmao | idk lmao |
| healthBarColor | FlxColor | FlxColor.BLACK | The color of your Character's healthbar. |
| trail | FlxTrail | null | idk lmao |

## Icons Information
- WIP

## Spritesheet Information
- The `PNG` and `XML` needs to be named `spritesheet`
- WIP

## Example Script
```
codeblock wip
```