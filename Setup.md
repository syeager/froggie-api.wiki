Purpose: Help developers set up their workstation to run the Froggie API.

# Steps
## Software
* [Visual Studio 2022](https://visualstudio.microsoft.com/downloads/)
  * Workloads:
    * ASP.NET and web development
    * Data storage and processing

## Run locally
* Download [source code](https://github.com/syeager/froggie-api)
* Open Froggie/Froggie.sln in Visual Studio
* Set build properties:
  * <img width="403" alt="image" src="https://github.com/syeager/froggie-api/assets/3910044/c5e6a9d1-a4f3-4f9e-8a1c-0b79f86b1a63">
  * Configuration: `Debug`
  * Startup Project: `Froggie.Api`
  * Profile: `Froggie.Api`
* Rebuild solution (CTRL + Shift + B)
* Run the API (F5)
* Got to the [Open API page](https://localhost:5001/swagger/index.html) in your browser