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
In KSSU, most data related to maps is restored in one file "/rom/mapdata". 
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

The color type Color15 used in the structure is the standard color type in DS:

	struct Color15{
		u5 r;
		u5 g;
		u5 b;
		u1 x;
	}


## Loading Target

Main Screen Extended Palette slot 2, plane 14 (background)

Main Screen Extended Palette slot 3, plane 14 (frontground)