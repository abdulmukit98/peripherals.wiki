
Max7219
|  Library  | Version |
|-----------|---------|
|MD_MAX72xx | 2.10.0  |
|MD_Parola  | 2.7.4   |

```
In MD_MAX library --> src --> MD_MAX72xx.h 

#define	USE_PAROLA_HW	0
#define	USE_FC16_HW	1
```

### print text
```
#include <MD_Parola.h>
#include <MD_MAX72xx.h>
#include <SPI.h>

const uint16_t WAIT_TIME = 1000;

#define MAX_DEVICES 4
#define CLK_PIN   13
#define DATA_PIN  11
#define CS_PIN    10

// Hardware SPI connection
MD_Parola P = MD_Parola(CS_PIN, MAX_DEVICES);
// Arbitrary output pins
// MD_Parola P = MD_Parola(DATA_PIN, CLK_PIN, CS_PIN, MAX_DEVICES);

void setup(void)
{
  P.begin();
}

void loop(void)
{
  P.print("MERT");
}
```

### scrolling text
> Open Example Parola_Scrolling  <br>
modify  
uint8_t scrollSpeed = 75;  <br>
uint16_t scrollPause = 50;  <br>
char newMessage[BUF_SIZE] = { "Hello! Enter new message?" }; <br>


> open serial monitor and adjust baud rate <br>
Enter text and send. it will display in matrix






