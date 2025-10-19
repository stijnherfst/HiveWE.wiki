# Format
```
Header:
int: version = 3
int: number "n" of sound definitions*

Data:
"n" times a sound definition structure

Sound Definition Structure:
String: name
String: path
String: eax
int: flags
int: fade-in rate
int: fade-out rate
int: volume
int: pitch
float: pitch variance 
int: priority
int: channel
float: distance min
float: distance max
float: distance cutoff
float: cone inside angle
float: cone outside angle
int: cone outside volume
float: cone orientation X
float: cone orientation Y
float: cone orientation Z
if version > 1 {
  String: name (yes, again)
  String: label SLK
  String: path (yes, again)
  int: dialogue ID
  String: production comments
  int: speaker name ID
  String: listener name
  byte[3]: asset flags
  String: speaker unit ID
  String: animation label
  String: animation group
  String: animation set filepath
  if version > 2 {
    byte: animation set filepath map relative
    int: unknown (always 1)
  }
}
```

# Explanation

```
String: name
```
Refers to the variable name within the scripting, is always prefixed with "gg_snd_" + whatever user defined to be the name of this sound.

```
String: path
```
Path to the sound file within either the game, or the map's imported assets.

```
String: eax
```
EAX or Sound environment with following possible values:
- DefaultEAXON
- CombatSoundsEAX
- KotoDrumsEAX
- SpellsEAX
- MissilesEAX
- HeroAcksEAX
- DoodadsEAX

```
int: flags
```
Flags values:
> 0x01 -> looping sound  
> 0x02 -> 3D sound  
> 0x04 -> stop sound out of range (false if 3D sound is false)  
> 0x08 -> music  
> 0x10 -> custom imported  

```
int: fade-in rate - default 0
int: fade-out rate - default 0
int: volume - default 105 (range [0-127]
float: pitch - default 1.0
float: pitch variance - default 1.0
int: priority - default 10
int: channel - default 0xFFFFFFFF
```
Channel can have one of the following values:
> 0: GENERAL  
> 1: UNIT_SELECTION  
> 2: UNIT_ACKNOWLEDGEMENT  
> 3: UNIT_MOVEMENT  
> 4: UNIT_READY  
> 5: COMBAT  
> 6: ERROR  
> 7: MUSIC  
> 8: USER_INTERFACE  
> 9: LOOPING_MOVEMENT  
> 10: LOOPING_AMBIENT  
> 11: ANIMATIONS  
> 12: CONSTRUCTIONS  
> 13: BIRTH  
> 14: FIRE  
> 15: LEGACY_MIDI  
> 16: CINEMATIC_GENERAL  
> 17: CINEMATIC_AMBIENT  
> 18: CINEMATIC_MUSIC  
> 19: CINEMATIC_DIALOGUE  
> 20: CINEMATIC_SFX1  
> 21: CINEMATIC_SFX2  
> 22: CINEMATIC_SFX3  
> 0xFFFFFFFF: GENERAL  

```
float: distance min - default: UINTMAX as float (4.2949673e9)
float: distance max - default: UINTMAX as float (4.2949673e9)
float: distance cutoff - default: 10000.0
float: cone inside angle - default: UINTMAX as float (4.2949673e9)
float: cone outside angle - default: UINTMAX as float (4.2949673e9)
int: cone outside volume - default: UINTMAX (0xFFFFFFFF)
float: cone orientation X - default: UINTMAX as float (4.2949673e9)
float: cone orientation Y - default: UINTMAX as float (4.2949673e9)
float: cone orientation Z - default: UINTMAX as float (4.2949673e9)
```
These fields matter only with 3D sounds. For cone angles read [here](https://learn.microsoft.com/en-us/windows/win32/xaudio2/sound-cones). And for cone orientation read [here](https://learn.microsoft.com/en-us/windows/win32/xaudio2/coordinates-of-3d-space).

```
if version > 1 {
  String: name (yes, again)
  String: label SLK
  String: path (yes, again)
```
This name field takes priority over the previous one, if it exists. Setting this name a different value causes the editor to overwrite the first name field to whatever was set in this field. Label SLK refers to sound label found in game's SLK, if the sound is not custom. Similar thing with path field as is with name.

```
  int: dialogue ID - default: 0xFFFFFFFF
  String: production comments - always empty
  int: speaker name ID - default: 0xFFFFFFFF
  String: listener name - always empty
  byte[3]: asset flags - default: 0 - TODO
  String: speaker unit ID - always empty
  String: animation label - always empty
  String: animation group - always empty
  String: animation set filepath - always empty
  if version > 2 {
    byte: animation set filepath map relative
    int: unknown (always 1)
  }
```
Unfortunately, there's no way to interact with these fields with the world editor, but the debug symbols' names of them do match with what conversation.json defines. Example below:
<img width="1134" height="700" alt="image" src="https://github.com/user-attachments/assets/06e267ee-6da9-455c-bb7f-66054447190f" />
