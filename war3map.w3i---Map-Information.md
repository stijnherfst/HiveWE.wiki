Contains general info about the map such as it's name, loading screen title/text/image, dimensions and camera bounds, and other general settings.

# Format
	uint32		format_version
	uint32		map_version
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