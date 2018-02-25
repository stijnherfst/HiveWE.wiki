Contains the definitions and positions of all the placed units and items in a map.

# Format
	char[4]		magic_number
	int32		format_version
	int32		subversion
	int32		units

And then units times a variable sized block with minimum size x bytes:  

	char[4]		unit_ID
	int32		variation
	float		coordinate X
	float		coordinate Y
	float		coordinate Z
	float		rotation angle
	float		scale X
	float		scale Y
	float		scale Z
	byte		flags
	int32		player number
	byte 		unknown
	byte 		unknown
	int32		health
	int32		mana
	int32		item_sets
		int32		dropable_items
			char[4]		item_id
			int32		drop_chance

	int32		gold
	float		target_acquisition
	int32		hero_level
	int32		inventory_items
		int32		inventory_slot
		char[4]		item_id

	int32		modified_abilities
		char[4]		ability_id
		int32		autocast_active
		int32		ability_level

	int32		is_random

		0 = Any neutral passive building/item, in this case we have
		int32		level
		byte 		item_class
		1 = random unit from random group (defined in the w3i), in this case we have
		int32		unit_group
		int32		position_number
		2 = random unit from custom table, in this case we have
		int32		available_units
			char[4]		random_unit_id
			int32		choice_chance

	int32		custom_color
	int32		waygate_destination_number
	int32		creation_number
