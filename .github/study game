// GBA Hardware Configuration Addresses
#define REG_DISPCNT     *(volatile unsigned short*)0x04000000
#define REG_KEYINPUT    *(volatile unsigned short*)0x04000130
#define BG0_CONTROL     *(volatile unsigned short*)0x04000008

// Tile RAM Map and Image Character Block Locations (Safe Arrays)
volatile unsigned short* tile_memory = (volatile unsigned short*)0x06000000;
volatile unsigned short* map_memory  = (volatile unsigned short*)0x06004000;
volatile unsigned short* palette_ram = (volatile unsigned short*)0x05000000;

// Button Key Hex Masks for the GBA D-Pad Input Controls
#define KEY_A           (1  0)    { link.y--; frame_delay(15); }
        if ((controls & KEY_DOWN) && link.y < 19) { link.y++; frame_delay(15); }
        if ((controls & KEY_LEFT) && link.x > 0)   { link.x--; frame_delay(15); }
        if ((controls & KEY_RIGHT) && link.x < 29) { link.x++; frame_delay(15); }

        // Redraw updated current player position on screen map space
        map_memory[link.y * 32 + link.x] = link.tile_index;

        // Basic Check: Has the player successfully walked into the Objective Marker Box?
        if(link.x == 15 && link.y == 6) {
            // Trigger celebration reward action flash background color swap sequence
            palette_ram[0] = 0x03E0; // Flash full green background
            frame_delay(50);
            palette_ram[0] = 0x1CAB; // Return background back to normal brown
            
            // Relocate objective quiz item box marker to an alternative map area
            map_memory[6 * 32 + 15] = 0; 
            link.x = 2; link.y = 2; // Respawn hero back to safety corner
            map_memory[12 * 32 + 5] = 2; // Place the next study question destination marker block
        }

        // Cycle sync frame step delay pace manager
        frame_delay(5);
    }
    return 0;
}
