#include<stdio.h>
#include<string.h>
#include<ctype.h>

void toLowerCase(char *str){
    for(int i = 0; str[i];i++){
        str[i] = tolower(str[i]);
    }
}

int main(){
    char input[256];
    printf("chatbot: Hello! I am a simple chatbot. Type 'bye' to exit.\n");

    while(1){
        printf("you :");
        fgets(input , sizeof(input),stdin);

        input[strcspn(input, "\n")] = 0;
        toLowerCase(input);

        if(strstr(input,"hello")||strstr(input,"hi")){
            printf("chatbot: Hello! How can I help you today?\n");

        }
        else if(strstr(input,"how are you")){
            printf("Chatbot: I am doing well,thank you! How about you?\n");

        }else if(strstr(input,"weather")){
            printf("Chatbot: I am not connected to internet, but I hope its sunny where you are! ");

        }else if(strcmp(input,"bye")== 0){
            printf("Chatbot: Goodbye! Have a great day!\n");
            break;
        }else{
            printf("Chatbot: I am sorry,I did'nt understand that. try asking about the weather or saying hello!\n");

        }
    }
    return 0;
}
