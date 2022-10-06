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
- You can place your icons either in
- `assets/your-mod/images/icons` (name it anything i guess)
- or
- `assets/your-mod/characters/your-character` (name it icons.png here)

## Spritesheet Information
- The `PNG` and `XML` needs to be named `spritesheet`

## Example Script
```haxe
function create() {
    character.frames = FNFAssets.getCharacterSparrow(character.curCharacter);
    character.isPlayer = true;

    character.healthIcon = "bf";
    character.healthBarColor = FlxColor.fromString("#31B0D1");

    character.animation.addByPrefix('idle', 'BF idle dance', 24, false);
    character.animation.addByPrefix('singUP', 'BF NOTE UP0', 24, false);
    character.animation.addByPrefix('singLEFT', 'BF NOTE LEFT0', 24, false);
    character.animation.addByPrefix('singRIGHT', 'BF NOTE RIGHT0', 24, false);
    character.animation.addByPrefix('singDOWN', 'BF NOTE DOWN0', 24, false);
    character.animation.addByPrefix('singUPmiss', 'BF NOTE UP MISS', 24, false);
    character.animation.addByPrefix('singLEFTmiss', 'BF NOTE LEFT MISS', 24, false);
    character.animation.addByPrefix('singRIGHTmiss', 'BF NOTE RIGHT MISS', 24, false);
    character.animation.addByPrefix('singDOWNmiss', 'BF NOTE DOWN MISS', 24, false);
    character.animation.addByPrefix('hey', 'BF HEY!!', 24, false);

    character.setOffset('idle', -5);
    character.setOffset("singUP", -29, 27);
    character.setOffset("singRIGHT", -38, -7);
    character.setOffset("singLEFT", 12, -6);
    character.setOffset("singDOWN", -10, -50);
    character.setOffset("singUPmiss", -29, 27);
    character.setOffset("singRIGHTmiss", -30, 21);
    character.setOffset("singLEFTmiss", 12, 24);
    character.setOffset("singDOWNmiss", -11, -19);
    character.setOffset("hey", 7, 4);

    character.positionOffset.y += 350;
    character.flipX = true;

    character.dance();
}
```