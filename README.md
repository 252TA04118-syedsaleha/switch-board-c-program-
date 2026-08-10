#include <stdio.h>

int main()
{
    int choice, status;

    printf("====================================\n");
    printf("        HOME SWITCH BOARD\n");
    printf("====================================\n");

    printf("\nAvailable Devices:\n");
    printf("1. Main Light\n");
    printf("2. Fan\n");
    printf("3. Tube Light\n");
    printf("4. TV\n");
    printf("5. AC\n");
    printf("6. Refrigerator\n");
    printf("7. Computer\n");
    printf("8. Room Light\n");
    printf("9. Outdoor Light\n");
    printf("10. Water Heater\n");

    printf("\nEnter the device number: ");
    scanf("%d", &choice);

    printf("\nChoose the operation:\n");
    printf("1. Turn ON\n");
    printf("2. Turn OFF\n");
    printf("Enter your choice: ");
    scanf("%d", &status);

    switch(choice)
    {
        case 1:
            if(status == 1)
                printf("\nMain Light is ON.\n");
            else if(status == 2)
                printf("\nMain Light is OFF.\n");
            else
                printf("\nInvalid operation.\n");
            break;

        case 2:
            if(status == 1)
                printf("\nFan is ON.\n");
            else if(status == 2)
                printf("\nFan is OFF.\n");
            else
                printf("\nInvalid operation.\n");
            break;

        case 3:
            if(status == 1)
                printf("\nTube Light is ON.\n");
            else if(status == 2)
                printf("\nTube Light is OFF.\n");
            else
                printf("\nInvalid operation.\n");
            break;

        case 4:
            if(status == 1)
                printf("\nTV is ON.\n");
            else if(status == 2)
                printf("\nTV is OFF.\n");
            else
                printf("\nInvalid operation.\n");
            break;

        case 5:
            if(status == 1)
                printf("\nAC is ON.\n");
            else if(status == 2)
                printf("\nAC is OFF.\n");
            else
                printf("\nInvalid operation.\n");
            break;

        case 6:
            if(status == 1)
                printf("\nRefrigerator is ON.\n");
            else if(status == 2)
                printf("\nRefrigerator is OFF.\n");
            else
                printf("\nInvalid operation.\n");
            break;

        case 7:
            if(status == 1)
                printf("\nComputer is ON.\n");
            else if(status == 2)
                printf("\nComputer is OFF.\n");
            else
                printf("\nInvalid operation.\n");
            break;

        case 8:
            if(status == 1)
                printf("\nRoom Light is ON.\n");
            else if(status == 2)
                printf("\nRoom Light is OFF.\n");
            else
                printf("\nInvalid operation.\n");
            break;

        case 9:
            if(status == 1)
                printf("\nOutdoor Light is ON.\n");
            else if(status == 2)
                printf("\nOutdoor Light is OFF.\n");
            else
                printf("\nInvalid operation.\n");
            break;

        case 10:
            if(status == 1)
                printf("\nWater Heater is ON.\n");
            else if(status == 2)
                printf("\nWater Heater is OFF.\n");
            else
                printf("\nInvalid operation.\n");
            break;

        default:
            printf("\nInvalid device number.\n");
    }

    printf("\n====================================\n");
    printf("       SWITCH BOARD PROGRAM END\n");
    printf("====================================\n");

    return 0;
}
