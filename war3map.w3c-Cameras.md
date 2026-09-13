# Format
```rs
i32 version
i32 camera_count
for camera in camera_count {
    f32 target_x
    f32 target_y
    f32 offset_z
    f32 rotation
    f32 angle_of_attack
    f32 distance
    f32 roll
    f32 field_of_view
    f32 far_clipping
    f32 near_clipping

    if editor_version >= 6071 {
        f32 local_pitch
        f32 local_yaw
        f32 local_roll
    }

    string  name
}
```


# Explanation
```rs
i32 version
```
Currently 2. Not much is known about other versions
