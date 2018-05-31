````c++
#include "ascii_art.cpp"

int main()
{
	system("cls");
	int x=10, y=10; // x and y denotes the postion where, the art is to be printed

	ascii_art("art.txt", x, y); // art.txt should contain the name of text file
        _getch();
	return 0;
}
````