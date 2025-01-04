# Localized Container Name
During my localization journey, I found structures made in Recurrent Complex, that had placed containers (chests, etc.) with hardcoded names when you open them (of course).  

The structure is as follows:  
```
{  
    CustomName: "Name"  
}  
```  

Localizator will check if the container name has a language key, and translates it.  

### Usage
Just rename your container on an Anvil with a language key:  
![image](https://github.com/user-attachments/assets/59675616-eee5-4949-8de3-884fe7cda450)

When you place it and open it, it'll have its name translated!  
![image](https://github.com/user-attachments/assets/77c363e1-4442-430c-85f9-64231901832b)  

## Charm crates
Charm adds its own containers (Crates, etc.).  
These containers manage the GUI by themselves.  
### Usage
Localizator Mixins into their code, so you can rename Charm's containers on an Anvil with a language key and it'll work as expected.  
![image](https://github.com/user-attachments/assets/c1b1eaee-be23-40e1-80fc-716b27123411)

When you place it and open it, it'll have its name translated!  
![image](https://github.com/user-attachments/assets/3c6b6ed6-d01a-43a7-97b1-ed2caf11018e)

