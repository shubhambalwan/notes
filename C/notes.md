# notes

## Strucure of C program
- A C program is divided into 6 main sections:
	1. Documentation
	2. Link
	3. Definition
	4. Global Declaration
	5. main() Function
	6. Subprogram

```
// Documentation Section
// Program to calculate the area of a circle

// Link Section
#include<stdio.h>

// Definition Section
#define PI 3.14

// Global Declaration Section
float area;
float calculateArea(float r);

// main() function section
int main() {
	float radius = 5.0;
	area = calculateArea(radius);
	return 0;
}

// Subprogram Section
float calculateArea(float r) {
	return PI * r * r;
}
```
---
