# Setup 
 Before you get started contributing to the Try .NET code base, please make sure you have the following:
 
 Contributing to dotnet try 
 -  [.NET Core 3.0 SDK](https://dotnet.microsoft.com/download/dotnet-core/3.0) 
 - Visual Studio / Code 
 - [dotnet try global tool](https://www.nuget.org/packages/dotnet-try/) 
 
 Contributing to the .NET Kernel
 -  [.NET Core 3.0 SDK](https://dotnet.microsoft.com/download/dotnet-core/3.0) 
 - Visual Studio / Code 
 - [dotnet try global tool](https://www.nuget.org/packages/dotnet-try/)

 `dotnet tool install -g dotnet-try --add-source https://dotnet.myget.org/F/dotnet-try/api/v3/index.json` 

 - Jupyter Environment 
 *Note: If you have the dotnet try global tool already installed, you will need to uninstall before grabbing the kernel enabled version of the dotnet try global tool.*

### Installing the kernel 

- If you have Jupyter using Anaconda then you should execute the commands below inside the Anaconda command prompt 
- Run the following command `dotnet try jupyter install`
![image](https://user-images.githubusercontent.com/2546640/63954737-93106e00-ca51-11e9-8c72-939f3f558d05.png)

### Test Installation 
-  In the Anaconda command prompt run the following command `jupyter kernelspec list`. 
You should see `.net` as one of the available kernels.
![image](https://user-images.githubusercontent.com/2546640/63955351-90624880-ca52-11e9-9c5a-d38aea5ade03.png)

- Run the following command `jupyter notebooks`.  This will launch a jupyter notebook.  
- Click New and select the .NET option.
![image](https://user-images.githubusercontent.com/2546640/63956064-c227df00-ca53-11e9-9df5-f103b8f7ebe6.png)

- Now your notebook is ready to execute .NET code. 
![image](https://user-images.githubusercontent.com/2546640/63956636-d0c2c600-ca54-11e9-9559-c2cc2e18d882.png)

 