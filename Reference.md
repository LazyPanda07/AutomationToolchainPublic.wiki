Plugin also add some functions that help with automation

## Execute Process
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166687045-ed377a41-6014-4f5d-82e6-7261922c4735.png)
### Parameters
```Url``` Url to execute  
  
```Parameters``` Process parameters  
  
```Code``` Return code of process  
  
```Out Std``` Process output  
  
```Err Std``` Error output  
  
```Optional Working Directory``` Change working directory
### Output
```Return Value``` Is process successful


## Execute Shell Command
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166687488-e0064cb1-1745-474d-b26a-49fd01380d8b.png)
### Parameters
```Command``` Shell command  
  
```Parameters``` Shell parameters  
  
```Code``` Return code of command  
  
```Out Std``` Shell output  
  
```Err Std``` Error output  
  
```Optional Working Directory``` Change working directory
### Output
```Return Value``` Is starting shell process successful


## Execute PowerShell Command
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166688623-2e991424-b0c0-4d7c-bae7-a9ff325cd144.png)
### Parameters
```Command``` PowerShell command  
  
```Parameters``` PowerShell parameters  
  
```Code``` Return code of command  
  
```Out Std``` Shell output  
  
```Err Std``` Error output  
  
```Optional Working Directory``` Change working directory
### Output
```Return Value``` Is starting PowerShell process successful


## Run On Main Thread
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166688188-5af79202-36cb-4bf5-9d39-24747c46c5a1.png)
### Parameters
```Delegate``` Function to run in main thread


## Create folder
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166688446-ac4699c3-d435-4369-8bc8-288ae0c53fa4.png)
### Parameters
```Path to New Folder``` Path to folder to create  
### Output
```Return Value``` Full path to created folder or empty string if error occurred


## Create Folder Tree
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166689097-348fe66a-3ad8-425e-b73d-47e4ec7399c3.png)
### Parameters
```Path to Last Folder``` Path with all needed folders
### Output
```Return Value``` Full path to last created folder


## Create File
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166689637-e0f587d9-15dc-433a-a2f3-b18e809e80de.png)
### Parameters
```Path to Folder``` Path to existing folder  
```File Name``` Name of file to create  
```Extension``` File extension without .  
```Data``` File content in UTF8
### Output
```Return Value``` Is file created successful 


## Create File from Array
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166690567-05cc465f-bac2-436b-beb0-7103bdbdcdcf.png)
### Parameters
```Path to Folder``` Path to existing folder  
```File Name``` Name of file to create  
```Extension``` File extension without .  
```Data``` File content in UTF8
### Output
```Return Value``` Is file created successful 


## Delete File
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166690851-a87d5e22-8910-4af1-871c-7210a8259424.png)
### Parameters
```Path to File``` Path to file to delete
### Output
```Return Value``` Is file deleted


## Delete Files
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166691043-599b3a27-b7d0-4d6e-b107-8bcd5adb28ce.png)
### Parameters
```Path to Files``` Array of paths to files to delete
### Output
```Return Value``` Array of deletions results


## Rename
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166691696-fbbe38f0-c54b-4da4-ad27-e6483dc29f52.png)
### Parameters
```New Name``` New file or folder name
```Old Name``` Current file or folder name
```Path``` Path to file or folder to rename
### Output
```Return Value``` Result of renaming


## Move
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166691975-4f3f9384-12f2-4cb5-a5ee-7515650db7fd.png)
### Parameters
```New Path``` Path to move file 
  
```Old Path``` Current file path
### Output
```Result Value``` Result of moving



