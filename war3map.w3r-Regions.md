# Format
```rs
i32	version
i32	region_count
for region in region_count {
	f32		left
	f32		bottom
	f32		right
	f32		top
	string	name
	i32		creation_number
	u8[4]	weather_effect_id 
	string	ambient_sound
	u8[4]	region_color
}
```


# Explanation
```rs
i32	version
```
Currently 5. Not much is known about other versions
```rs
i32	region_count
for region in region_count {
	f32		left
	f32		bottom
	f32		right
	f32		top
	string	name
	i32		creation_number
	u8[4]	weather_effect_id 
```
(ex.: "RLlr" for "Rain Lordaeron Light Rain")
   If all the chars are set to 0, then weather effect is disabled.
```rs
	string	ambient_sound
```
(a sound ID name defined in the w3s file like "gg_snd_HumanGlueScreenLoop1")
```rs
	u8[4]	region_color
```
(used by the World Editor) (BB GG RR AA)
```rs
}
```