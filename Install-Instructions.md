### Windows - Instructions for downloading:

## .NET Runtime Installed
If you already have the .net runtime installed or you don't mind installing the runtime on your machine, use the following instructions:

1. Download the file "Notepad.Light-v1.0.0.x.zip" to your local hard drive
2. Extract the zip file contents to a local folder on your computer
3. Run the file "setup.exe"

Note: If you see the following error, you will want to download the runtime for .NET 6:

https://dotnet.microsoft.com/download/dotnet/6.0

![](https://github.com/desjarlais/desjarlais.github.io/blob/master/img/net6runtime.jpg)

## Portable
If you would like to use a fully portable version of the application, download the file "Notepad Light.exe".  This has everything needed for the application as well as all of the .net runtime included in the .exe.  

### ClickOnce / AutoUpdate download
If you would like to have a setup/install type experience, you can use the following instructions to get the installer which should allow updates to be pushed automatically to the application.

[Click Here](https://desjarlais.github.io/PublishedApps/NotepadLight/Publish.html) for ClickOnce AutoUpdate Version

* To install ClickOnce AutoUpdate, click on the Install link and then click the Install button
* This will download a file called "setup.exe" and you will likely get prompted, correctly about this potentially being a dangerous download
* Depending on your browser, you will need to decide whether to keep / download the file
* Once the file is downloaded, you can run "setup.exe" and it will install the .Net Runtime if it does not exist
* Then it will install the application
* With this version, once updates are made to the application, the app should notice the changes and prompt you to download and install the new changes.


### MacOS/Linux Instructions

1. Download the file "Notepad.Light-v1.0.0.6.zip" and extract the contents to a folder on your hard drive
2. Download and install the .NET 6 runtime for your particular OS from here https://dotnet.microsoft.com/download/dotnet/6.0

![](https://github.com/desjarlais/desjarlais.github.io/blob/master/img/runtimeinstall.jpg)

3. Open a command prompt and change the path to the folder from Step 1
4. type the command "dotnet "Notepad Light.dll"" without the outer quotation marks