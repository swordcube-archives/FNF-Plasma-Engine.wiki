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
| animTimer | Float | 0 | How long the Character stays on a special anim for. |
| holdTimer | Float | 0.0 | How long a Character can stay on a singing pose for before going back to idle. |
| specialAnim | Bool | false | Chooses whether or not the Character can do an animation that overrides singing animations. Set this before playing the animation and set animTimer to however long you want it to play for! |
| debugMode | Bool  | false | This is for debugging stuff, You don't need to change this. |
| cameraPosition | FlxPoint | (0, 0) | Change the camera position of the Character. |
| positionOffset | FlxPoint | (0, 0) | Change the general position offset of the Character. |
| healthBarColor | FlxColor | FlxColor.BLACK | The color of your Character's healthbar. |
| trail | FlxTrail | null | Gives your Character a trail like Spirit in Thorns. |

## Icons Information
- WIP

## Spritesheet Information
- The `PNG` and `XML` needs to be named `spritesheet`
- WIP

## Example Script
```
codeblock wip
```