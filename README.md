#include <iostream>
#include <windows.h>
#include <string>

int main()
{
    SetConsoleCP(1251);
    SetConsoleOutputCP(1251);

  
   
    int arr[5] ;
    
    for (int i = 0; i < 5;i++) {
        std::cin >> arr[i];
        
    }
    int max_value = arr[0];
     for (int i = 0; i < 5; i++) {
         
        if(arr[i] > max_value) {
            max_value = arr[i];
        }
      
    }
     std::cout << "Максимальные числа: " << max_value << " " << std::endl;
     
    
    return 0;
}
