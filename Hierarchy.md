Warcraft loads its game files from a set of MPQ archives (before v1.30) or the CASC archive (v1.30+ of the game). These are basically ZIP files with all of the game's textures, models, and other data inside. There are multiple MPQ files and to load a file, they have to be checked in a specific order.

The aliases file `FileAliases.json`, if found (using the same method), contains alternative file paths to check (for the current file). It must be checked recursively to find all files.

	// pseudo-code
	function open_file(path)
		// Try paths until a file is found:
		// The first path that is found, opens/returns that file
		IF LOCAL_FILES: <fs_root_directory>/<path>
		ELSEIF HD+TEEN: <map>/"_hd.w3mod:_teen.w3mod:"<path>
		ELSEIF HD: <map>/"_hd.w3mod:"<path>
		ELSEIF EXISTS IN MAP: <map>/<path>
		ELSEIF HD: <gamedata>/"war3.w3mod:_hd.w3mod:_tilesets/"<tileset>".w3mod:"<path>
		ELSEIF HD+TEEN: <gamedata>/"war3.w3mod:_hd.w3mod:_teen.w3mod:"<path>
		ELSEIF HD: <gamedata>/"war3.w3mod:_hd.w3mod:"<path>
		ELSEIF EXISTS IN GAMEDATA: <gamedata>"war3.w3mod:_tilesets/"<tileset>".w3mod:"<path>
		ELSEIF (GAME, ENUS): <gamedata>"war3.w3mod:_locales/enus.w3mod:"<path>
		ELSEIF TEEN: <gamedata>"war3.w3mod:_teen.w3mod:"<path>
		ELSEIF: <gamedata>"war3.w3mod:"<path>
		ELSEIF: <gamedata>"war3.w3mod:_deprecated.w3mod:"<path>
		ELSEIF check aliases recursively: open_file(get_alias_for(path))
		ELSE: error, not found
	endfunction

The tileset MPQ is a little special as you can only add it to the hierarchy once you have partially loaded the `war3map.w3e` file. It is located in one of the game's MPQs and you will have to search through them in the above specified order with the exception of the tileset MPQ, as you have not loaded it yet.

For an implementation check [Hierarchy.ixx](https://github.com/stijnherfst/HiveWE/blob/master/src/Base/Hierarchy.ixx#L54)

PS: The order of MPQs for older patches is described in [Extracting game files (MPQ and CASC)](https://www.hiveworkshop.com/threads/extracting-game-files-mpq-and-casc.330895/)
