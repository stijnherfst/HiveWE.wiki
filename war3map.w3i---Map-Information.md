Contains general info about the map such as it's name, loading screen title/text/image, dimensions and camera bounds, and other general settings.

# Format
	uint32		format_version
	uint32		map_version
	if (format_version >= 28) {
		uint32		editor_version;
		uint32		game_version_major;
		uint32		game_version_minor;
		uint32		game_version_patch;
		uint32		game_version_build;
	}
	c_string	name
	c_string	author
	c_string	description
	c_string	suggested_players
	float[8]	camera_bounds
	int[4]		camera_bounds_complements
	uint32		playable_area_width
	uint32		playable_area_height
	uint32		flags
	char		tileset

	uint32		loading_screen_number
	c_string	loading_screen_model
	c_string	loading_screen_text
	c_string	loading_screen_title
	c_string	loading_screen_subtitle

	uint32		game_data_set

	c_string	prologue_screen_model
	c_string	prologue_text
	c_string	prologue_title
	c_string	prologue_subtitle

	uint32		uses_fog
	float		fog_start_z_height
	float		fog_end_z_height
	float		fog_density
	uint8		fog_color_red
	uint8		fog_color_green
	uint8		fog_color_blue
	uint8		fog_color_alpha

	uint32		weather_id
	c_string	custom_sound_environment
	uint8		custom_light_tileset

	uint8		water_color_red
	uint8		water_color_green
	uint8		water_color_blue
	uint8		water_color_alpha

	if (format_version >= 28) {
		uint32		script_type
	}

	uint32		players
		uint32		internal_number
		uint32		type
		uint32		race
		uint32		fixed_start_position
		c_string	name
		float		starting_position_x
		float		starting_position_y
		uint32		ally_low_priorities_flag
		uint32		ally_high_priorities_flag
		if (format_version >= 31) {
			uint32		enemy_low_priorities_flags
			uint32		enemy_high_priorities_flags
		}

	uint32		forces
		uint32		focus_flags
		uint32		player_masks
		c_string	name

	uint32		available_upgrades
		uint32		player_flags
		char[4]		id
		uint32		level
		uint32		availability

	uint32		available_tech
		uint32		player_flags
		char[4]		id

# Explanation  
	uint32		format_version  
| Format | Game |
|--------|------|
| 18     | RoC  |
| 25     | TFT  |
| 28     | 1.31 |
| 31     | 1.32 |

	uint32		map_version
The map version which is incremented by one in the editor for everytime the map is saved

	uint32		editor_version;
	uint32		game_version_major;
	uint32		game_version_minor;
	uint32		game_version_patch;
	uint32		game_version_build;

	c_string	name  
The map it's name used for displaying ingame. Before the map has fully downloaded the filename is shown instead.

	c_string	author
	c_string	description
	c_string	suggested_players
Shown in the map preview window in the game browser

	float[8]	camera_bounds
	int[4]		camera_bounds_complements
	uint32		playable_area_width
	uint32		playable_area_height  
?

	uint32		flags

The flags for the map where the values are:

> 0x0001: hide minimap in preview screens  
> 0x0002: modify ally priorities  
> 0x0004: melee map  
> 0x0008: playable map size was large and has never been reduced to medium (?)  
> 0x0010: masked area are partially visible  
> 0x0020: fixed player setting for custom forces  
> 0x0040: use custom forces  
> 0x0080: use custom techtree  
> 0x0100: use custom abilities  
> 0x0200: use custom upgrades  
> 0x0400: map properties menu opened at least once since map creation  
> 0x0800: show water waves on cliff shores  
> 0x1000: show water waves on rolling shores  

With the following being version >=25 only  
> 0x2000: unknown  
> 0x4000: unknown  
> 0x8000: item classification  
> 0x10000: water tinting

With the following being version >=31 only 
> 0x20000: accurate probability for calculations  
> 0x40000: custom ability skins

	char		tileset

The map tileset which can be one as defined in the specification for war3map.w3e

	uint32		loading_screen_number
	c_string	loading_screen_model
	c_string	loading_screen_text
	c_string	loading_screen_title
	c_string	loading_screen_subtitle

	uint32		game_data_set

	c_string	prologue_screen_model
	c_string	prologue_text
	c_string	prologue_title
	c_string	prologue_subtitle

	uint32		uses_fog
	float		fog_start_z_height
	float		fog_end_z_height
	float		fog_density
	uint8		fog_color_red
	uint8		fog_color_green
	uint8		fog_color_blue
	uint8		fog_color_alpha

	uint32		script_type

0 for Jass and 1 for Lua

	uint32		weather_id
	c_string	custom_sound_environment
	uint8		custom_light_tileset

	uint8		water_color_red
	uint8		water_color_green
	uint8		water_color_blue
	uint8		water_color_alpha

	uint32		players
		uint32		internal_number
		uint32		type
		uint32		race
		uint32		fixed_start_position
		c_string	name
		float		starting_position_x
		float		starting_position_y
		uint32		ally_low_priorities_flag
		uint32		ally_high_priorities_flag
		uint32		enemy_low_priorities_flags
		uint32		enemy_high_priorities_flags

	uint32		forces
		uint32		focus_flags
		uint32		player_masks
		c_string	name

	uint32		available_upgrades
		uint32		player_flags
		char[4]		id
		uint32		level
		uint32		availability

	uint32		available_tech
		uint32		player_flags
		char[4]		id