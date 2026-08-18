// GBA Hardware Configuration Addresses
#define REG_DISPCNT     *(volatile unsigned short*)0x04000000
#define REG_KEYINPUT    *(volatile unsigned short*)0x04000130
#define BG0_CONTROL     *(volatile unsigned short*)0x04000008

// Button Key Hex Masks for the GBA D-Pad Input Controls
#define KEY_RIGHT       (1 << 4)
#define KEY_LEFT        (1 << 5)
#define KEY_UP          (1 << 6)
#define KEY_DOWN        (1 << 7)

// Player Coordinate Struct tracking grid positions
typedef struct {
    int x;
    int y;
    int tile_index;
} Hero;

// 21st Century Literature Question Blueprint
typedef struct {
    int question_number; 
    int correct_x;       
    int correct_y;       
} LitQuestion;

// ==========================================
// 21ST CENTURY LITERATURE STUDY DATA BLOCK
// ==========================================
LitQuestion literature_quiz[] = {
    {1, 5, 5},   // Q1 Answer is Zone A (Left Side Zone)
    {2, 20, 5},  // Q2 Answer is Zone B (Right Side Zone)
    {3, 5, 5}    // Q3 Answer is Zone A (Left Side Zone)
};

void frame_delay(int loops) {
    for(volatile int i = 0; i < loops * 1200; i++);
}

int main(void) {
    // Standard pointers inside the function to prevent initialization memory crashes
    volatile unsigned short* tile_memory = (volatile unsigned short*)0x06000000;
    volatile unsigned short* map_memory  = (volatile unsigned short*)0x06004000;
    volatile unsigned short* palette_ram = (volatile unsigned short*)0x05000000;

    // Mode 0: Text/Tile Map Display Engine. Turn on Background 0 (BG0)
    REG_DISPCNT = 0x0000 | 0x0100;
    BG0_CONTROL = 0x0800 | 0x0000;

    // --- SETUP PALETTE COLOR BLOCKS ---
    palette_ram[0] = 0x1CAB; // Background Dark Ground Dirt Brown
    palette_ram[1] = 0x7FFF; // Player White Details
    palette_ram[2] = 0x03E0; // Answer Zone A (Green Block)
    palette_ram[3] = 0x001F; // Answer Zone B (Red Block)

    // --- TILES SETUP ---
    for(int i = 0; i < 16; i++) {
        tile_memory[i] = 0x0000; // Empty Ground
    }
    
    // Player Character Canvas Matrix
    tile_memory[16] = 0x0110; tile_memory[17] = 0x1111; tile_memory[18] = 0x1111; tile_memory[19] = 0x1111;
    tile_memory[20] = 0x0110; tile_memory[21] = 0x0110; tile_memory[22] = 0x1111; tile_memory[23] = 0x0110;

    // Answer Block Graphics
    for(int i = 32; i < 48; i++) { tile_memory[i] = 0x2222; } // Zone A Pattern
    for(int i = 48; i < 64; i++) { tile_memory[i] = 0x3333; } // Zone B Pattern

    int current_question = 0;
    int total_questions = 3;

    Hero link = {12, 12, 1}; // Start hero in center field stage layout

    while(1) {
        unsigned short controls = ~REG_KEYINPUT;

        // Clear entire 32x32 screen grid map field canvas to zero tracking index arrays
        for (int y = 0; y < 32; y++) {
            for (int x = 0; x < 32; x++) {
                map_memory[y * 32 + x] = 0;
            }
        }

        // Spawn Interactive Choice Answer Zone Targets onto the active scene canvas layout
        map_memory[5 * 32 + 5] = 2;   // Choice A Area Block Marker spawned on Left
        map_memory[5 * 32 + 20] = 3;  // Choice B Area Block Marker spawned on Right

        // Process Player D-Pad Navigation Controls
        if ((controls & KEY_UP) && link.y > 0)    { link.y--; frame_delay(15); }
        if ((controls & KEY_DOWN) && link.y < 19) { link.y++; frame_delay(15); }
        if ((controls & KEY_LEFT) && link.x > 0)   { link.x--; frame_delay(15); }
        if ((controls & KEY_RIGHT) && link.x < 29) { link.x++; frame_delay(15); }

        // Render player into current updated canvas tracking block array location
        map_memory[link.y * 32 + link.x] = link.tile_index;

        // Core Game Logic Loop: Did player walk into an Answer Destination block?
        int target_x = literature_quiz[current_question].correct_x;
        int target_y = literature_quiz[current_question].correct_y;

        if (link.x == target_x && link.y == target_y) {
            // Correct answer detected! Flash entire palette map background green
            palette_ram[0] = 0x03E0;
            frame_delay(60);
            palette_ram[0] = 0x1CAB; // Restore normal background
            
            // Advance study session target to next literature question block index pointer array
            current_question = (current_question + 1) % total_questions;
            
            // Reset player avatar position to safety spawn area
            link.x = 12; 
            link.y = 12;
        } 
        else if ((link.x == 5 && link.y == 5 && target_x != 5) || (link.x == 20 && link.y == 5 && target_x != 20)) {
            // Incorrect answer detected! Flash entire palette map background red
            palette_ram[0] = 0x001F;
            frame_delay(60);
            palette_ram[0] = 0x1CAB;
            
            // Reset player to central safety spawn area to try reading the material again
            link.x = 12; 
            link.y = 12;
        }

        frame_delay(5);
    }
    return 0;
}
