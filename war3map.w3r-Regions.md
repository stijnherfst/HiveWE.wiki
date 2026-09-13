# Format
```rs
i32 version
i32 region_count
for region in region_count {
    if version == 1 {
        i32     left
        i32     bottom
        i32     right
        i32     top
    }
    if version >= 2 {
        f32     left
        f32     bottom
        f32     right
        f32     top  
    }

    string  name
    if version >= 1 {
        i32     creation_number
    }
    if version >= 3 {
        u8[4]   weather_effect_id
    } 
    if version >= 4 {
        string  ambient_sound
    }
    if version >= 5 {
        u8[4]   region_color
    }
    if version >= 7 {
        i32   block_camera
        i32   alpha_tile_minimap_color
    }
}
```


# Explanation
```rs
i32 version
```
Currently 5. Not much is known about other versions
```rs
for region in region_count {
    if version == 1 {
        i32     left
        i32     bottom
        i32     right
        i32     top
    }
    if version >= 2 {
        f32     left
        f32     bottom
        f32     right
        f32     top  
    }

    string  name
    if version >= 1 {
        i32     creation_number
    }
    if version >= 3 {
        u8[4]   weather_effect_id
```
(ex.: "RLlr" for "Rain Lordaeron Light Rain")
If all the chars are set to 0, then weather effect is disabled.
```rs
    } 
    if version >= 4 {
        string  ambient_sound
    
```
(a sound ID name defined in the w3s file like "gg_snd_HumanGlueScreenLoop1")
```rs
    }
    if version >= 5 {
        u8[4]   region_color
    
```
(used by the World Editor) (BB GG RR AA)
```rs
    }
    if version >= 7 {
        i32   block_camera
        i32   alpha_tile_minimap_color
    }
}
```