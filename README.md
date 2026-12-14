# GRAPHICS-IN-C
graphics mode
void main()
#include <graphics.h>
#include <conio.h>
 {
    int gd = DETECT, gm;
    initgraph(&gd, &gm, "c:\\TURBOC\\BGI");
    circle(200,200, 50);
    rectangle(100, 100,300, 300);
    line(100, 100,300, 300);
    getch();
    closegraph();
}