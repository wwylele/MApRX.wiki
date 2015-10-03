# About The Notes
Most data structures are written in C-style structure, but without any byte alignment. That means there is NO padding between members, neither at the beginning nor the end of data, unless mentioned explicitly.

All data is in little endian.

I use these type notation:
 - `s8`, `s16`, `s32`
8 bits, 16 bits, 32 bits signed int type
 - `u8`, `u16`, `u32`
8 bits, 16 bits, 32 bits unsigned int type
 - `p16`, `p32`
16 bits, 32 bits pointer type
 - `ux` (x stand for some number)
x bits unsigned int type
 - `b1`
1 bit boolean type
 - `[x]`
a x-element array
 - `LZ77{...}`
the data in the brackets is compressed using LZ77 (With code 0x10) algorithm.

# Overall Structure
In KSSU, most data related to maps is restored in one file "/rom/map01/mapdata". 
This file consists of three parts:


    struct "/rom/map01/mapdata"{

        /* Part A - Rooms Table */
        struct{
            p16 FrontgroundPaletteSlot;
            p16 FrontgroundTileSetSlot;
            p16 FrontgroundBlockSetSlot;
            p16 MapSlot;
            p16 BackgroundPaletteSlot;
            p16 BackgroundTileSetSlot;
            p16 BackgroundScreenDataSlot;
        }[548] RoomSlots;
    
        /* Part B - Subfiles Allocation Table */
        p32[1350] SubfileAddress; //The array size may changed after editing
    
        /* Part C - Subfiles image */
        struct SubfileType_*** Subfiles[1350]; // The array size is the same of SubfileAddress

    }

There are totally 548 rooms in the game, including one debug room (the last one), and probably some unused rooms. The first part stores the information which map and graphic sets to use for each room. Each ***Slot member is a pointer to an element in Part B, which then points to a subfile in Part C. Some rooms may use the same palette, tile set, block set or screen data, but two rooms always use two map subfiles, even if their content is the same.

Using the same palette doesn't mean using the same tile set, block set or screen data.

Some rooms may have null value (0x0000) for some slots:
 - Rooms without background have null value for their three background related slots.
 - No room has null value for MapSlot.
 - No room has null value for frontground related slots, except for room #70, whose only non-null slot is its MapSlot!

Pointers in part B correspond with subfiles in part C, with the same order.

Their are 5 different types for subfiles:
 - Palette
 - Tile set
 - Block set
 - Map
 - Screen data

# Palette Subfiles
	struct SubfileType_Palette{

		/* Header Part */
		u16 DataLength; //always 0x200
		u8 AnimationThreadCount; 

		/* Data Part */
		struct Color15 Colors[256];
    
		/* Animation Part */
		/* More explaination of this part please refer to the paragraph *Animation*
		struct PltAnimationThread{
			u7 FrameCount;
			b1 ?;
			u8 CommandTotalLength; //the total length in bytes of array Commands
			u16 TotalColorCount; //equal to the sum of EachFrameColorCount
			struct PltAnimationCommand_***{
				u8 Code;
				params...
			}Commands[...];
			u8 EachFrameColorCount[FrameCount]; // value 0 means 256
			u8 EachFrameDestinationColorID[FrameCount];
			struct{
				struct Color15 Colors[EachFrameColorCount[i]];
			}Frames[FrameCount]
		}AnimationThreads[AnimationThreadCount]
	}

The color type `Color15` used in the structure is the standard color type in DS:

	struct Color15{
		u5 r;
		u5 g;
		u5 b;
		u1 x;
	}


## Loading Target

Main Screen Extended Palette slot 2, plane 14 (background)

Main Screen Extended Palette slot 3, plane 14 (frontground)


# Tile Set Subfiles

A "tile" is a 8x8 pixels graphic unit. The graphic of background and frontground
are made of tiles.

A tile set subfile contains all tiles that background or frontground can uses,
and describes the animation applied on tiles.

	struct SubfileType_TileSet{

		/* Header Part */
		u16 CompressedDataLength; //can be 0. see below
		u16 Unknown; // always 0
		u16 TileCount; // often 0x400 but not always
		u8 Compressed; 
		u8 AnimationThreadCount;

		/* Data Part */
		LZ77{ 
			/* This part is compressed only if Compressed=true
			 * In the case without compression, the member
			 * CompressedDataLength is 0
			 */
			struct TileData Tiles[TileCount];
		}

		#if(AnimationThreadCount==0) EOF here!

		#else /* Animation Part */
		u32 TotalFrameTilesLength; //in bytes. = 64*sum(EachFramTileCount)
		struct{
			u8 FrameCount;
			u8 CommandTotalLength; //in bytes
			struct TilesAnimationCommand_***{
				u8 Code;
				params...
			}Commands[...];
			u16 EachFrameTileCount[FrameCount];
			u16 EachFrameDestinationTileID[FrameCount]?;
		}AnimationThreads[AnimationThreadCount]
		struct LZ77Partition{
			 u16 CompressedPartitionLength; //0 means eof
			 LZ77{
				 ...
			 }
		}CompressedPartitions[...]; //Only 0761.bin has more than 1 partition
		/* after uncompress all the partition and put them together,
		   it will be in this structure:
		   struct TileData FrameData[ThreadCount][FrameCount[i]][EachFrameTileCount[j]];
		*/
    
	}

The type `TileData` is the standard 8x8-8bpp-tile type in DS:

	struct TileData{
		u8[8][8] ColorIndexForEachPixel;
	}



## Loading Target

VRAM 0x06030000 (background)

VRAM 0x06020000 (frontground)

## Animation

In some scene, the game need to present animating images (waving water, spark, twinkling stars, etc.). An animation system is used to achieve these: both palette and tile set can have several threads, and each thread executes a sequence of commands that apply changing on the data, according to the time. A thread also contain some frames, each of which contain the data that can be used when applying changing.

The animation timer seems in the rate of 60Hz, the same as DS screen frame rate. But sometimes the game can change the timer rate: an example is that in VS.DEDEDE of Spring Breeze, the audience speed up their animation when Dedede get hurted.

Palette animation and tile set animation share the same command set. A command begins with a one-byte code with 0~2 bytes parameters followed. There are 8 kind of commands (determined by their code):

	 Code       Param Length(bytes)  Parameters               Descriptions 
	|----------|--------------------|------------------------|-------------------------------------------
	| 0        | 0                  | -                      | Jump to the begining of the sequence
	|          |                    |                        | to perform the main loop.
	|          |                    |                        | This is always the end of the sequence.
	|----------|--------------------|------------------------|-------------------------------------------
	| 1        | 1                  | u8 Duration            | Wait for a certain duration before executing
	|          |                    |                        | the next command.
	|----------|--------------------|------------------------|-------------------------------------------
	| 2        | 1                  | u8 LoopTimes           | Mark as the begining of a sub loop.
	|----------|--------------------|------------------------|-------------------------------------------
	| 3        | 0                  | -                      | The end of a sub loop. 
	|          |                    |                        | Counting up the loop time and check if it 
	|          |                    |                        | reach the requirment of the last code 2
	|          |                    |                        | command. If so, reset the loop counter and
	|          |                    |                        | execute the next command; otherwise jump 
	|          |                    |                        | to the last code 2 command.
	|----------|--------------------|------------------------|-------------------------------------------
	| 4        | 1                  | u8 FrameID             | Copy the specified frame to its destination.
	|----------|--------------------|------------------------|-------------------------------------------
	| 5        | 2                  | u8 FrameID             | (Only seen in palettes)
	|          |                    | u8 MixingDuration      | Mix the specified frame with its destination.
	|          |                    |                        | Linear interpolation is performed during
	|          |                    |                        | the mixing (?).
	|          |                    |                        | This command will not perform a waiting.
	|          |                    |                        | The moment the command executed, the mixing 
	|          |                    |                        | begins and next command (usually a code 1 
	|          |                    |                        | command) is executed immediately.
	|----------|--------------------|------------------------|-------------------------------------------
	| 6        | 2                  | u8 FrameID             | (Only seen in palettes)
	|          |                    | u8 TimePeriod          | Begin left shifting (i.e. ABCDE->BCDEA) periodictly
	|          |                    |                        | on the destination data specified by the frame.
	|          |                    |                        | This command will not perform a waiting.
	|          |                    |                        | The moment the command executed, the shifting
	|          |                    |                        | begins and next command (usually a code 1 
	|          |                    |                        | command) is executed immediately.
	|          |                    |                        | The shifting operation will continue until 
	|          |                    |                        | next code 4 command is executed (?).
	|----------|--------------------|------------------------|-------------------------------------------
	| 7        | 2                  | u8 FrameID             | (Only seen in palettes)
	|          |                    | u8 TimePeriod          | Similar to code 7 command,
	|          |                    |                        | but do right shifting (i.e. ABCDE->EABCD)
	|----------|--------------------|------------------------|-------------------------------------------

# Block Set Subfiles

A "block" is 24x24 pixels unit that compose the map (and the frontground image). A block consist 9 tiles and a special field indicating what the block actually is (solid block, water, star block, etc. ). I call it "the essence" of the block.

	struct SubfileType_BlockSet{

		/* Header Part */
		u16 CompressedDataLength;
		u16 BlockCount;

		/* Data Part */
		LZ77{
			struct{
				struct ScreenData Scrs[3][3];
			}Blocks[BlockCount];

			u8 EssenceForEachBlock[BlockCount];
		}
	}

The type `ScreenData` is the standard screen data in DS:

	struct ScreenData{
		u10 TileID;
		b1 HorizontalFlip;
		b1 VerticalFlip;
		u4 PaletteID; //always 0 in "/rom/mapdata"(?). Set to 14 after loading
	}


## Loading Target

Somewhere in WRAM, then the screen data will be loaded to VRAM 0x06000000

# Map Subfiles

	struct SubfileType_Map{

		/* Header Part*/
		u16 CompressedDataLength;
		u16 Width; //in blocks
		u16 Height; //in blocks
		u16 FrontgroundTopClip; //in pixels
		u16 FrontgroundBottomClip;
		u16 FrontgroundLeftClip;
		u16 FrontgroundRightClip;
		s16 BackgroundHorizontalOffset; //in pixels
		s16 BackgroundVerticalOffset;
		s16 BackgroundHorizontalSpeed; /**TODO: in what unit **/
		s16 BackgroundVerticalSpeed;
		u8 =struct{
			u2 WindScale; //zero means no wind
			u2 WindDirection; //{0,1,2,3}={up,right,down,left}
			u3 unused;
			b1 Unknown;
		}Global Effect
		u8 BGM; /**TODO: list **/
		u8 ItemCount;
		u8 ItemPalette[5]; /**TODO: how it works in detail **/

		/* Data Part */
		LZ77{
			/* Note: the following data is always compressed,
			 * even if it increase its size after compression!
			 */
			struct CellData{
				u15 BlockID;
				b1 HasScript;
			}Cells[Height][Width];

			struct ItemData{
				u8 Species; //i.e. what it is, a Waddle Dee or a 1UP?

				u6 Behavior?;
				b1 ?;
				b1 RebornAfterDeath?; //Often seen set for foods, but not for M fruits or 1UP

				u8 Parameter; //e.g. treasure ID for treasure boxes

				u7 Category; //i.e. is it an enemy, or food?
				b1 HasScript?; //works well for all maps except map#431, item#0

				s16? CoordinateX;/**TODO: is these signed? */
				s16? CoordinateY;
			}Items[ItemCount];

			struct ScriptData_***{
				u8 Code; //range in 1~6. If zero is read, its EOF
				u15 HostID;
				b1 HostIsAItem;
				/* HostIsAItem=true : HostID is the ID of the host item
				 * HostIsAItem=false: HostID is the ID of the host cell(=x+y*Width)
				 */
				params... //Structure determined by Code. More details see below
			}Scripts[...];

			u8 EOF=0;
		}
	}

## Items

////mess stuff
Each species belongs to one category.
That is, items with the same species must be with the same category.


## Category Table

    01 : Player, only for Species#0
    02 : Small enemy
    03 : Middle boss
    04 : Boss
    05 : Supporting item?
    06 : Transport?
    10 : Meta Knights?
    11 : Goal games,...
    12 : Bottoms,... 



## Scripts

There are 6 kinds of scripts existing. Their structure in detail:

	struct ScriptData_BlockChange{
		u8 Code=1;
		u15 HostId;
		b1 HostIsAItem;

		/* Params */
		u8 ListSize;
		u16 BlockIDList[ListSize];
	}
	struct ScriptData_CellBinding?{
		u8 Code=2;
		u15 HostId;
		b1 HostIsAItem;

		/* Params */
		u16 CellX; //in blocks
		u16 CellY; //in blocks
	}
	struct ScriptData_Transport{
		u8 Code=3;
		u15 HostId;
		b1 HostIsAItem;

		/* Params */
		u16 DestinationRoomID; 
		u16 DestinationX; //in blocks
		u16 DestinationY; //in blocks
	}
	struct ScriptData_ItemBinding{
		u8 Code=4;
		u15 HostId;
		b1 HostIsAItem;

		/* Params */
		u8 BoundItemID;
	}
	struct ScriptData_Timer?{
		u8 Code=5;
		u15 HostId;
		b1 HostIsAItem;

		/* Params */
		s16 TimeDelay?;
	#if TimeDelay>=0
		u8 Zero;
		u8 Unknown;
	#endif
	}
	struct ScriptData_MetaKnightsGenerator{
		u8 Code=6;
		u15 HostId;
		b1 HostIsAItem;

		/* Params */
		u8 ListSize;
		u16 MetaKnightsIDList[ListSize];
	}

# Screen Data Subfiles

	struct{

		/* Header Part */
		u16 CompressedDataLength;
		u16 Width; //in tiles
		u16 Height; //in tiles;
    
		/* Data Part */
		LZ77{
			struct ScreenData Scrs[Height][Width];
		}

		/**TODO: EOF here? */
	}