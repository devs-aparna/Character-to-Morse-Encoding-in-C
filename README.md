# Character-to-Morse-Encoding-in-C
A C program that encodes English characters into Morse code using parallel arrays.
    
    #include<stdio.h>
    #include<ctype.h>
    int main() 
    {
    char letters[]={'A','B','C','D','E','F','G','H','I','J','K','L','M','N','O','P','Q','R','S','T','U','V','W','X','Y','Z',' '};
    char *morse[]={".-","-...","-.-.","-..",".","..-.","--.","....","..",".---","-.-",".-..","--","-.","---",".--.","--.-",".-.","...","-","..-","...-",".--","-..-","-.--","--..","/"};
    
    char character;
    printf("Enter the character to find its morse code:\n");
    scanf("%c",&character);
    int found=0;
    for(int i=0;i<27;i++)
    {
        if(letters[i]==toupper(character))
        {
            printf("The morse code for %c is %s",character,morse[i]);
            found=1;
            break;
        }
    }
    if(found!=1)
    {
        printf("The input is invalid. Please enter a valid character.\n");
    }
    
    return 0;
    }
