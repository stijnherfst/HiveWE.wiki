This is the tileset file. It contains all the data about the tilesets of the map. Let's say the map is divided into squares called "tiles". Each tile has 4 corners. In 3D, we define surfaces using points and in this case tiles are defined by their corners. I call one tile corner a "tilepoint". So if you want a 256x256 map, you'll have 257x257 tilepoints. That's also why a tile texture is defined by each of its four tilepoints. A tile can be half dirt, one quarter grass and one quarter rock for example. The first tilepoint defined in the file stands for the lower left corner of the map when looking from the top, then it goes row by row. Tilesets are the group of textures used for the ground. 

# Format

Here is the file format:

	char[4]		"W3E!"
	int32		w3e format version [0B 00 00 00]h = version 11
	char		main tileset [TS]
	int32		Custom tilesets flag (1 = custom tileset, 0 = no custom tileset)
	int32		Amount 'a' of ground tilesets used (Maximum is 16)
	char[4][a] 	Ground tilesets IDs (tilesets table)
	int32		Amount 'b' of cliff tilesets used (Maximum is 16)
	char[4][b] 	Cliff tilesets IDs (cliff tilesets table)
	int32		Width of the map + 1 = Mx
	int32		Height of the map + 1 = My
	float		Horizontap center offset of the map
	float		Vertical center offset of the map

Then width * height tilepoints, each 7 bytes long:

	int16		ground_height
	int16		water_height + boundary_flag
	4bits		flags
	4bits		ground_texture
	4bits		ground_variation
	4bits		cliff_variation
	4bits		cliff_texture
	4bits		layer_height

# Explanation
	char[4]		"W3E!"
A constant string at the start of the war3map.w3e file used to identify it.

	int32		w3e format version [0B 00 00 00]h = version 11
The version. Seems to always be 11? Needs more investigation

	char		main tileset [TS]
This is the main tileset for the map. Each tileset has an .mpq in the game mpqs which contains some specific textures for this tileset like water or cliff textures. It can be one of the following:

	A	Ashenvale
	B	Barrens
	C	Felwood
	D	Dungeon
	F	Lordaeron Fall
	G	Underground
	L	Lordaeron Summer
	N	Northrend
	Q	Village Fall
	V	Village
	W	Lordaeron Winter
	X	Dalaran
	Y	Cityscape
	Z	Sunken Ruins
	I	Icecrown
	J	Dalaran Ruins
	O	Outland
	K	Black Citadel


