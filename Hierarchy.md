Warcraft loads its game files from a set of MPQs. These are basically zip files with all of the game its textures, models, and other data inside. There are multiple MPQ archives and they have to be checked for files that you want to load in a specific order.

	Map _hd.w3mod:
	Map
	Warcraft Directory
	war3.w3mod:_hd.w3mod:_tilesets/ + tileset + .w3mod:
	war3.w3mod:_hd.w3mod:
	war3.w3mod:_tilesets/ + tileset + .w3mod:
	war3.w3mod:_locales/ + locale + .w3mod:
	war3.w3mod:
	war3.w3mod:_deprecated.w3mod:
	aliases.json

The aliases file contains path name transformations that you will have to check recursively.

The tileset MPQ is a little special as you can only add it to the hierarchy once you have partially loaded the war3map.w3e file. It is again located in one of the game MPQs and you will have to search through them in the above specified order with the exception of the tileset MPQ as you have not loaded it yet.

For an implementation check [Hierarchy.cpp](https://github.com/stijnherfst/HiveWE/blob/master/Base/Hierarchy.cpp)
