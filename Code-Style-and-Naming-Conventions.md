# Coding Style
As this project is based on FreeRTOS, their suggested [FreeRTOS-Coding-Style](https://www.freertos.org/FreeRTOS-Coding-Standard-and-Style-Guide.html) is to use as a guideline.  
Nevertheless, we made our specifications for simplicity as this is a starter project.

## Naming conventions

### File Suffixes
Header-Files and
Source-Files
```
fileName.h
fileName.c
```
### RTOS tasks
```
vTaskName
```
### RTOS Handles
```
MyName
```

### Functions
```
myFunction
```
### Variables
```
my_variable
```
### DEFINES
```
MY_DEFINE
```

## Code Documentation (Commenting)

This project's documentation uses [Doxygen](https://www.doxygen.nl/manual/docblocks.html).  
How to do so is show in the following

### Files
The following can (optional) be set at the top of a file.
```
/**
 * @file buttons.h
 * @author Leon Stegmann
 * @brief provides the structs and functions for the use of buttons
 */
```
### Functions
The documentation of functions should be done in the header-file.
```
/**
 * @brief here shortly describe what the function does or is for
 * @param a here shortly described
 * @param b here shortly described
 * @return describe what it returns in which condition
 */
int myFunction(int a, int b);
```

### Structs (Classes)
```
/**
 * @brief a brief Description
 *
 * A more detailed explanation
 * 
 */
struct object {
    int x; /**< what this parameter is used for */
    int y; /**< what this parameter is used  for */
} 
```
### Variables
Herefor inline comments should be used.
```
int i; //iterator for the while-loop 
```

## Spacing
```
if (condition == true) {

} else {

}
```
```
void myFuction() {

}
```

## Structs
```
typedef struct object object_t;

struct object{
   char name[10];
   int color;
   SemaphoreHandle_t lock;
};
```
## Private and Public usage




