Welcome to the AutomationToolchainPublic wiki!

## Reference
[Link](https://github.com/LazyPanda07/AutomationToolchainPublic/wiki/Reference)

## How to use
* Create Blueprint class from ToolchainAction class  
![image](https://user-images.githubusercontent.com/40473939/166660169-42e59509-a6b6-4e33-bc5a-ee49b66125b4.png)
* Override these methods  
![image](https://user-images.githubusercontent.com/40473939/166660283-b355d9cf-93d3-476c-b404-d0d530d61c64.png)  
Initialization method allows to initialize class  
Execute method will be called in separate thread
* Put your logic in Execute method
* If you want to stop execution toolchain you can set ```Continue Toolchain``` to false  
![image](https://user-images.githubusercontent.com/40473939/169577027-568b605b-8926-45ce-a656-920e82b0c2d1.png)
* Create Data Asset from ToolchainDataAsset  
![image](https://user-images.githubusercontent.com/40473939/166661115-0c843d38-7cd9-4f06-86fb-dc8057a1f5de.png)  
![image](https://user-images.githubusercontent.com/40473939/166661199-53e04540-80cb-4802-b15c-7d26ffe9a083.png)
* Fill Actions array in Toolchain Data Asset category in your data asset  
![image](https://user-images.githubusercontent.com/40473939/166661394-f34da601-6006-4729-9409-15545ba48b01.png)
* Plugin will execute actions in order you specify in array
* Open plugin window  
![image](https://user-images.githubusercontent.com/40473939/166661593-6d5b6f31-a9ec-4537-8471-ec08493b3330.png)
* Select your data asset  
![image](https://user-images.githubusercontent.com/40473939/166661653-e01bbefa-cf8b-46f9-84b1-cdfd2ffb892c.png)
* Press Execute toolchain(or use hotkey Ctrl + Shift + E)  
![image](https://user-images.githubusercontent.com/40473939/166661877-6575e29a-264e-4c68-9062-eef0ba63bddd.png)


