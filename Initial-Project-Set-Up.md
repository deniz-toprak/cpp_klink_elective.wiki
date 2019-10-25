For the project set-up we follow mostly the SFML Tutorial on setting up the project and installing the dependencies.

In case you want to have everything handled by Visual Studio itself we'd recommend using [NuGet](https://www.nuget.org/) as you can find there the [SFML Libraries](https://www.nuget.org/packages?q=SFML). 

**But beware** during the course we include SFML manually in Visual Studio and set up the dependencies via the project properties in the Visual Studio Solution -> This means **the repository reflects a solution where we do not utilise NuGet as package manager!**

## Step 1: Download everything and have Visual Studio installed

This step is quite self-explanatory. Go over to [Prerequisites](https://github.com/deniz-toprak/cpp_klink_elective/wiki/Prerequisites) of this wiki and look for the files you need to download and install.

## Step 2: Adjust the Property Sheets Values

As we will not make any recommendations on how to set up your own personal project structure or where to save third party libraries you will need to make some adjustments in order to make the linking process for building and debugging the project work.

### 2.1 Adjust the Values in the Property Sheet / Property Manager

Both in Visual Studio 2017 and Visual Studio 2019 you can access the Property Manager via **'View' -> 'Other Windows' -> 'Property Manager'** 

After opening the Properties under 'Common Properties/User Macros' you need to adjust the values of following macros:

* **SFMLLibDir**: The value should represent the path to the 'lib' folder in the SFML library
* **SFMLIncludeDir**: The value should represent the path to the 'include' folder in the SFML library


The dynamic link library (**.dll**) located in [SFMLEngine Directory] (https://github.com/deniz-toprak/cpp_klink_elective/tree/master/cpp_klink_elective/SFMLEngine) are taken from [SFML](https://www.sfml-dev.org/). Those files underlie [SFML License](https://www.sfml-dev.org/license.php).
