Purpose: Help developers set up their workstation to run the Froggie API.

# Steps
## Software
* [Visual Studio 2022](https://visualstudio.microsoft.com/downloads/)
  * Workloads:
    * ASP.NET and web development
    * Data storage and processing
* [Git](https://git-scm.com/downloads)

## Run locally
* Download [source code](https://github.com/syeager/froggie-api)
* Open Froggie/Froggie.sln in Visual Studio
* Set build properties:
  * Configuration: `Debug`
  * Startup Project: `Froggie.Api`
  * Profile: `Froggie.Api`
* Rebuild solution (CTRL + Shift + B)
* Run the API (F5)
* Got to the [Open API page](https://localhost:5001) in your browser