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
    byte: animation set filepath is map relative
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