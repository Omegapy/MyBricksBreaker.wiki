~~~cpp
/*--------------------------
 |                         |
 |  Ball state enumerator  |
 |                         |
 --------------------------*/
const enum BALL_STATE { BALL_NORMAL = 0, BALL_DOUBLE_SIZE, BALL_HALF_SIZE, BALL_DOUBLE_SPEED, BALL_HALF_SPEED };

/*--------------------------
 |                         |
 |  Ball collision state   |
 |                         |
 --------------------------*/
const enum BALL_COLLISION { BALL_MISS_PADDLE = 0, BALL_COLLIDED };

/*----------------------------
 |                           |
 |  Paddle state enumerator  |
 |                           |
 ----------------------------*/
const enum PADDLE_STATE { NORMAL = 0, PAD_DOUBLE_SIZE,  PAD_HALF_SIZE};

/*------------------------------
 |                             |
 |  Window size enumerator    |
 |                             |
 ------------------------------*/
const enum ORIGINAL_WINDOW_SIZE { WIN_WD = 800, WIN_HT = 800 };

/*------------------------------
 |                             |
 |   Brick Types enumerator    |
 |                             |
 ------------------------------*/
const enum BRICK_TYPES { 
	B_LIGHTGRAY = 0, B_GRAY, B_YELLOW, B_ORANGE, B_PINK, B_RED, B_MAROON,
	B_GREEN, B_LIME, B_DARKGREEN, B_SKYBLUE, B_BLUE, B_DARKBLUE, B_PURPLE, B_VIOLET, B_DARKPURPLE,
	B_BEIGE, B_BROWN, B_DARKBROWN, B_MAGENTA
};

~~~