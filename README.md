# ECE 528/L - Robotics and Embedded Systems with Lab
**CSU Northridge**

**Department of Electrical and Computer Engineering**

## Image Processing Lab

### Overview:

This lab aims to provide an introduction to the Serial Peripheral Interface (SPI) communication protocol, using a TFT LCD display. At the same time, it also gives basic image processing on a microcontroller using a Sobel edge detection algorithm. 

### Components Used:

The Image Processing lab interfaces with the following:

* User LEDs and push buttons of the TI MSP432 LaunchPad
* Adafruit 1.8" Color TFT LCD Display with microSD Card Breakout - ST7735R - [Product Link](https://www.adafruit.com/product/358)

The `img` folder contains the source images (`cat.jpg` and `pikachu.png`). They were converted to the
`cat` and `pikachu` arrays in the CCS project using `tools/image_to_st7735.py`.


### Analysis and Results:

A majority of the lab's drivers for the LCD and image processing were provided to begin with. The key updates/modifications that were done to the source code can be found below in the Lab Task sections. Even so, prior to updating the source code, we are asked to answer the following question. 

***Switch between the two images a few times and observe how long it takes to redraw the LCD?***

It takes about 0.5s to update the image completely.

#### Lab Tasks

##### ***Task 1***

The first task was to add an additional image of Pikachu that would rotate between the `Cat` and `Pikachu` images by pressing the S1 button. While doing so, the LED1 would remain off. The other part was having the image run through the Sobel edge detection algorithm and display its output for whichever image was being displayed. The expected functionality can be seen below. 

![Part1table](./Report%20Images/ExpectedResultspart1_Table.png)
![Part1](./Report%20Images/ExpectedResultspart1.png)

To accomplish this task, the code used can be seen below, as well as image outputs that were recorded when running with this code.


```c
int main(void)
{
    // Ensure that interrupts are disabled during initialization
    DisableInterrupts();

    // Initialize the 48 MHz Clock
    Clock_Init48MHz();

    // Initialize the built-in red LED
    LED1_Init();

    // Initialize the user buttons S1 (P1.1) and S2 (P1.4)
    Buttons_Init();

    // Initialize EUSCI_A0_UART
    EUSCI_A0_UART_Init_Printf();

    // Initialize the ST7735 LCD using EUSCI_A3_SPI.
    // Note: Use INITR_BLACKTAB or INITR_GREENTAB if the colors or edges look wrong
    ST7735_InitR(INITR_REDTAB);

    // Enable the interrupts used by the modules
    EnableInterrupts();

    printf("ST7735 LCD Demo\n");

    printf("Character test\n");
    Character_Test();

    printf("Graphics test\n");
    Graphics_Test();

    printf("Shapes test\n");
    Shapes_Test();

    // Main test: Compute the edge-detected image once, and then switch between the
    // original and the edge-detected image with the push buttons

   //  printf("Applying Sobel edge detection\n");
   //  Edge_Detection_Sobel(cat, cat_edges, CAT_WIDTH, CAT_HEIGHT);

    uint8_t image_index = 0;                    // Index of the selected image in images[]
    uint8_t showing = SHOWING_ORIGINAL;
    uint8_t previous_button_status = Get_Buttons_Status();

    printf("Displaying original image (S1: next image, S2: edges)\n");
    Display_Cat_Image(images[image_index], "Current: Original");
    LED1_Output(0);

    while(1)
    {
        uint8_t button_status = Get_Buttons_Status();

        // If S1 on the MSP432 LaunchPad is pressed,
        // display the original image and only redraw if it is not already shown on the LCD
        if ((button_status == S1_PRESSED))
        {

            image_index = image_index + 1;
            if (image_index >= NUMBER_OF_IMAGES)
            {
                image_index = 0;
            }

            printf("Displaying original image %d\n", image_index);
            Display_Cat_Image(images[image_index], "Current: Original");
            LED1_Output(0);
            showing = SHOWING_ORIGINAL;
        }

        // If S2 on the MSP432 LaunchPad is pressed,
        // display the filtered image (edge detection)
        else if ((button_status == S2_PRESSED) && (showing != SHOWING_EDGES))
        {

            printf("Applying Sobel edge detection\n");
            Edge_Detection_Sobel(images[image_index], edge_image, CAT_WIDTH, CAT_HEIGHT);

            printf("Displaying edge-detected image\n");
            Display_Cat_Image(edge_image, "Current: Edges");
            LED1_Output(1);
            showing = SHOWING_EDGES;


        }

        previous_button_status = button_status;
        Clock_Delay1ms(10);

    }
}
```

![Cat](./Report%20Images/Cat.jpg)
![CatE](./Report%20Images/Cat_edge.jpg)
![Pika](./Report%20Images/Pika.jpg)
![PikaE](./Report%20Images/Pika_Edge.jpg)



##### ***Task 2***

As for the last task, it asks us to add an additional screen for whenever the S2 button is pressed again while displaying the edge screen of the images (or, in short, a double press of S2). For reference, these are the expected results. 

![Part2table](./Report%20Images/ExpectedResultspart2_Table.png)
![Part2](./Report%20Images/ExpectedResultspart2.png)



To add this functionality, it only needed us to add the following function before the `main()`.


```c
void Display_Name_And_Color()
{
char first_name[] = "Daniel";
char last_name[] = "Silva Rios";
// ST7735_Color565(red, green, blue): each value is from 0 to 255
uint16_t favorite_color = ST7735_Color565(255, 114, 0);
// Upper half (rows 0 to 79): white background
ST7735_FillRect(0, 0, ST7735_TFTWIDTH, ST7735_TFTHEIGHT / 2, ST7735_WHITE);
// Write the first and last name in black, one character at a time
for (int i = 0; first_name[i] != '\0'; i++)
{
ST7735_DrawCharS(4 + (i * 12), 20, first_name[i], ST7735_BLACK,
ST7735_WHITE, 2);
}
for (int i = 0; last_name[i] != '\0'; i++)
{
ST7735_DrawCharS(4 + (i * 12), 44, last_name[i], ST7735_BLACK, ST7735_WHITE,
2);
}
// Lower half (rows 80 to 159): favorite color
ST7735_FillRect(0, ST7735_TFTHEIGHT / 2, ST7735_TFTWIDTH, ST7735_TFTHEIGHT / 2,
favorite_color);
}

```

As well as updating `main()` with an additional `else if` statement, shown below, that goes after the S2 button statement but before the statement storing the previous button press state. 

```c
        else if((button_status == S2_PRESSED) && (previous_button_status == S2_PRESSED))
        {
            Display_Name_And_Color();
        }

```


By implementing this, we achieve the expected functionality, and a verification image can be seen below. 

![Name_Color](./Report%20Images/Name_Color.jpg)



## Known Issues or Limitations

Only holds a limited amount of images, so having them pre-saved can always be possible. 

## Author Contributions

N/A

## References

1. MSP432P401R SimpleLink Microcontroller LaunchPad Development Kit User's Guide - [Link](https://docs.rs-online.com/3934/A700000006811369.pdf)

1. MSP432P401R Datasheet - [Link](https://www.ti.com/lit/ds/slas826e/slas826e.pdf)

1. MSP432P4xx SimpleLink Microcontrollers Technical Reference Manual - [Link](https://web.archive.org/web/20200402132841/http:/www.ti.com/lit/ug/slau356i/slau356i.pdf)

1. ST7735R Driver Reference: -  [Link](https://cdn-shop.adafruit.com/datasheets/ST7735R_V0.2.pdf)