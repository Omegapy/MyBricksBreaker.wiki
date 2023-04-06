~~~cpp
/*----------------
                
   Ball struct  
                
 ----------------*/
struct Ball {

	float x = 0.0f,
		  y = 0.0f,
		  velocityX = 250.0f, // x-axis, Change in location in a direction 
		  velocityY = 250.0f, // y-axis, Change in location in a direction 
		  radius = 4.0f;

	Color color = WHITE;

	void draw()
	{
		DrawCircle((int)x, (int)y, radius, color);
	}
};

/*-------------------
                   
   Paddle struct   
                  
 -------------------*/
struct Paddle {

	float x = WIN_WD / 2.0f + 5,
		  y = WIN_HT - 100.0f,
		  speed = 400.0f,
		  width = 80.0f,
		  height = 8.0f;

	Color color = WHITE;

	Rectangle rect()
	{
		return Rectangle{ x , y , width, height };
	}

	void draw()
	{
		DrawRectangleRec(rect(), color);
	}
};

/*-------------------
                   
    Brick struct   
                   
 -------------------*/
struct Brick {

	float x = 0.0f,
		  y = 0.0f,
		  width = 46.0f,
		  height = 22.0f;

	Color color = WHITE;

	bool isAlive = true;

	Rectangle rect_collision() // utilized to check ball collision
	{
		return Rectangle{ x , y , width + 8, height + 8};
	}

	Rectangle rect() // utilized to construct rectangle with rounded edges
	{
		return Rectangle{ x , y , width, height };
	}

	void draw()
	{
		DrawRectangleRounded(rect(), 0.2f, 4, color);// Draw rectangle with rounded edges
		DrawRectangleRoundedLines(rect(), 0.2f, 4, 2.0f, DARKGRAY); // Draw rectangle with rounded edges outline
	}
};

/*-------------------
                   
    Aiming line    
                   
 -------------------*/
struct DottedLine {

	int startX = 0,
		startY = 0,
		endX = 0,
		endY = 0,
		numDots = 10;
	int slope = 0;
	
	Color color = WHITE;

	bool isAlive = false;
};
~~~