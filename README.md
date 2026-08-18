// GBA Hardware Configuration Addresses
#define REG_DISPCNT     *(volatile unsigned short*)0x04000000
#define REG_KEYINPUT    *(volatile unsigned short*)0x04000130
#define VRAM            (volatile unsigned short*)0x06000000

// Video Mode 3 Setup: 240 pixels wide by 160 pixels high
#define MODE3           0x0003
#define BG2_ENABLE      0x0400

// Simple Color Macros (15-bit BGR colors)
#define COLOR_BLACK     0x0000
#define COLOR_WHITE     0x7FFF
#define COLOR_GREEN     0x03E0
#define COLOR_RED       0x001F

// Basic 8x8 font bitmap tracking layout for uppercase letters and symbols
const unsigned char simple_font[30][8] = {
    {0x18,0x24,0x42,0x42,0x7E,0x42,0x42,0x42}, // A
    {0x7C,0x42,0x42,0x7C,0x42,0x42,0x42,0x7C}, // B
    {0x3C,0x42,0x40,0x40,0x40,0x40,0x42,0x3C}, // C
    {0x78,0x44,0x42,0x42,0x42,0x42,0x44,0x78}, // D
    {0x7E,0x40,0x40,0x78,0x40,0x40,0x40,0x7E}, // E
    {0x42,0x42,0x24,0x18,0x18,0x24,0x42,0x42}, // X
    {0x3C,0x42,0x04,0x08,0x10,0x00,0x10,0x00}, // ?
    {0x00,0x00,0x7E,0x00,0x00,0x7E,0x00,0x00}  // =
};

// Data layout template for questions
typedef struct {
    char question_id;  // 0=A, 1=B, 2=C, 3=D, 4=E, 5=X, 6=?, 7==
    char correct_choice; // 0 for A, 1 for B
} QuizQuestion;

// ==========================================
// ENTER YOUR STUDY CONTENT HERE
// ==========================================
// Question 1: IS MITOCHONDRIA THE POWERHOUSE? (A=YES, B=NO)
// Question 2: DOES DELTA PLAY GBA GAMES? (A=YES, B=NO)
QuizQuestion my_quiz[] = {
    {0, 0}, // Question 1 targets 'A' (YES) as correct
    {3, 0}  // Question 2 targets 'A' (YES) as correct
};

// Function to safely plot a single individual pixel onto the hardware VRAM canvas
void draw_pixel(int x, int y, unsigned short color) {
    if(x >= 0 && x < 240 && y >= 0 && y < 160) {
        VRAM[y * 240 + x] = color;
    }
}

// Function to draw text blocks letter by letter
void draw_char(int x, int y, int index, unsigned short color) {
    for (int row = 0; row < 8; row++) {
        unsigned char bits = simple_font[index][row];
        for (int col = 0; col < 8; col++) {
            if (bits & (0x80 >> col)) {
                draw_pixel(x + col, y + row, color);
            }
        }
    }
}

// Simple delay frame ticker loop to prevent screen buttons from bouncing too fast
void delay(int frames) {
    for(volatile int i = 0; i < frames * 2000; i++);
}

int main(void) {
    // Activate 15-bit Bitmap Video Display Mode 3
    REG_DISPCNT = MODE3 | BG2_ENABLE;
    
    int current_idx = 0;
    int total_questions = 2;
    int state = 0; // 0 = showing question, 1 = correct, 2 = incorrect

    while(1) {
        // Read active real-time console controller keys
        unsigned short keys = ~REG_KEYINPUT;
        
        // Clear screen background frame to full black color
        for(int p = 0; p < 240*160; p++) VRAM[p] = COLOR_BLACK;

        if (state == 0) {
            // Draw a basic question symbol indicator pattern setup
            draw_char(20, 40, my_quiz[current_idx].question_id, COLOR_WHITE);
            draw_char(32, 40, 6, COLOR_WHITE); // '?'
            
            // Render instructions text blocks
            draw_char(20, 80, 0, COLOR_GREEN);  // 'A'
            draw_char(28, 80, 7, COLOR_WHITE);  // '='
            draw_char(36, 80, 1, COLOR_WHITE);  // 'B' (Signifying True options)

            draw_char(20, 100, 1, COLOR_RED);   // 'B'
            draw_char(28, 100, 7, COLOR_WHITE);  // '='
            draw_char(36, 100, 2, COLOR_WHITE);  // 'C' (Signifying False options)

            // Read Input actions
            if (keys & (1 << 0)) { // Button A pressed
                if(my_quiz[current_idx].correct_choice == 0) state = 1; else state = 2;
                delay(15);
            }
            if (keys & (1 << 1)) { // Button B pressed
                if(my_quiz[current_idx].correct_choice == 1) state = 1; else state = 2;
                delay(15);
            }
        } 
        else if (state == 1) { // Correct Answer Frame Screen Mode state
            draw_char(100, 70, 0, COLOR_GREEN); // Render 'A' character glyph
            
            if (keys & ((1 << 0) | (1 << 1))) {
                current_idx = (current_idx + 1) % total_questions;
                state = 0;
                delay(15);
            }
        } 
        else if (state == 2) { // Wrong / Incorrect Feedback screen rendering state
            draw_char(100, 70, 5, COLOR_RED); // Render 'X' symbol character glyph
            
            if (keys & ((1 << 0) | (1 << 1))) {
                state = 0;
                delay(15);
            }
        }

        // Delay buffer loop step sync cycle
        delay(5);
    }
    return 0;
}
