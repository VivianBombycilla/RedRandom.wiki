**THIS WIKI IS INCOMPLETE AND NOT REGULARLY UPDATED. IT'S HERE SO THAT I HAVE ANY IDEA WHAT I'M DOING SOMETIMES**
### 
# RedRandom5
Plays Pokemon Red Randomly in BizHawk Emulator. At least my 5th attempt hence the name. For an example of a very similar program, see https://www.youtube.com/watch?v=hgO7bEn4j0M.

## Requirements
- Pokemon Red ROM
- [Bizhawk Emulator 2.6.1](https://github.com/TASVideos/BizHawk/releases/) (No guarantee it will work on previous or subsequent versions of Bizhawk, or any other emulator.)
- Windows, probably (I don't think Lua Console is available on the Mac version of Bizhawk, though I'm not sure.)

## Instructions
### Downloading
1. You should have downloaded all the requirements, as well as the files in this git.
2. Put the files in this git somewhere in the Bizhawk folder (I use "\Lua", the Lua folder)
3. Create a folder called "Savestates" in that folder (So that's "\Lua\Savestates" for me).
### Running
4. Edit the editable variables in RedRandom5.LUA
5. **Open Tools -> TASStudio and close it.** (This is necessary, until [this Bizhawk issue is resolved](https://github.com/TASVideos/BizHawk/issues/2525). Also I keep forgetting to do this.)
6. Open Tools -> Lua Console.
7. In the Lua Console window, go to Script -> Open Script
8. The program will now play Pokemon Red Randomly!
### Additional
- Config -> Speed/Skip -> Skip 0 (never). I'm not exactly sure if this matters, but it might. It probably doesn't.
- Config -> Hotkeys, Pause. Setting the Pause Hotkey to something like Escape is super helpful. I use it a lot.
- **The random seed should be the same, for the same save file name.** I'll fix that at some point.
- You can delete the save states that you don't need in the Savestates folder.

# Resources
## BizHawk

[Lua Functions for BizHawk](http://tasvideos.org/Bizhawk/LuaFunctions.html)

[.NET Color struct (for Graphics)](https://docs.microsoft.com/en-us/dotnet/api/system.drawing.color)

[The future of Lua on BizHawk](https://github.com/TASVideos/BizHawk/issues/2260)

## Pokemon

[List of locations by index number (Generation I)](https://bulbapedia.bulbagarden.net/wiki/List_of_locations_by_index_number_(Generation_I))

[Pokémon Red/Blue:RAM map](https://datacrystal.romhacking.net/wiki/Pok%C3%A9mon_Red/Blue:RAM_map)

[Pokémon Generation 1 Maps](https://vgmaps.com/Atlas/GB-GBC/index.htm#PokemonRedVersion)

# Information
Description: This script will play Pokemon Red Randomly. Game information is saved in save files, which are updated periodically.

## Randomness
The program uses the in-built Lua math.random function, and math.randomseed to be reproduceable.

On every frame, one single button is pressed. 

## Save Files
Save files can be used to continue a run with reproduceable and predictable, and still random, results. They can also be used to find the progress of the character in the same, or to even display statistics about the character's journey.

### Buttons ({save_file_name}_buttons.txt)

Contains information about the number of frames any button is pressed. 

The first line contains the number of frames played.

The next 8 lines contain the number of frames the corresponding button has been pressed, in this order: Up, Down, Left, Right, Start, Select, A, B.

### Positions ({save_file_name}_positions.txt)

Contains information about the number of frames the player character has been in a given position. 

The first line contains the number of frames played.

The next line contains the number of lines that follow it.

The rest of the lines contain four numbers. The first three are the map, the x-position, and the y-position, and the fourth is the number of frames the player has been at that position.

## Functions
Descriptions of the functions used in this program can be found in the Functions section

# Functions

### Initialization
create_file_names()

	Creates the file name variables.
	
create_new_update_variables()

	Create update variable names.

initialize_savefiles()

	Initializes all save files.

### Save files

#### Buttons
update_buttons()

	Updates button save file with the variable new_buttons.
	
transfer_buttons(from_name,to_name)

	Transfers button save file.

save_new_buttons(buttons_array)

	Writes buttons to a new save file.

update_buttons_variable()

	Updates the variable new_buttons.

#### Positions

save_new_positions(positions_array)

	Writes positions to a new save file.

transfer_positions(from_name,to_name,length)

	Function used in the other function update_positions. Length is the number of positions.

update_positions_variable()

	Updates the variable new_positions.

update_positions()

	Updates position save file with the variable new_positions.

### Update
set_random_button()

	Sets random button, and sets the input to the random button.

update_update_variables()

	Updates the variables that update the save files.
	
update_savefiles()

	Updates save files, adding the new update variables to the existing data.
	
### Loading
try_opening_savefiles()

	Helper function that opens and closes every savefile if it exists. If it doesn't exist, throws an exception.

check_savefiles()

	Checks the frames of save files, to make sure everything is okay. Returns true if it's good, false if it's not.

load_saves()

	Loads the save files and the state on the emulator, and sets the RNG to be predictable.

fix_rng(frames)

	Fixes the RNG by the number of frames indicated.

get_frame_from_save(file_name)

	Gets the frame listed in the save file with the given file name. Since the frame in each save file is the frame, 

