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

## Log in as test user
* Call the [/users/log-in](https://localhost:5001/swagger/index.html#/Users/LogInUser_LogIn) endpoint
  * <img width="193" alt="image" src="https://github.com/syeager/froggie-api/assets/3910044/856e44f2-d348-4b6c-9905-6d093a8d509c">
  * email: `user@froggie.com`
  * password: `abc`
* Copy the `accessToken` in the Response body
  * <img width="897" alt="image" src="https://github.com/syeager/froggie-api/assets/3910044/753d8d85-da5e-488d-ac2b-54e11cd48355">
* Authorize
  * Click Authorize at the top
    * <img width="141" alt="image" src="https://github.com/syeager/froggie-api/assets/3910044/2ae9666e-11bf-43f1-b182-19802cd14c2b">
  * <img width="477" alt="image" src="https://github.com/syeager/froggie-api/assets/3910044/44ce08a3-6905-437b-9fd8-9a4ed2f723d1">
  * Value: `Bearer {accessToken}`
* Should now be authorized
  * <img width="480" alt="image" src="https://github.com/syeager/froggie-api/assets/3910044/13774540-34d1-4144-87bb-362646fa3f2a">
  * Click Close
  * Authorize button should now be "locked"
    * <img width="123" alt="image" src="https://github.com/syeager/froggie-api/assets/3910044/96b741ef-7355-4256-9ec1-aeb2916ef234">
* Test by calling the [/users/get-page](https://localhost:5001/swagger/index.html#/Users/GetUserPage_GetPage) endpoint
  * You should get a 200 with the `Test User` as the only entry in result
    * <img width="340" alt="image" src="https://github.com/syeager/froggie-api/assets/3910044/f5046258-691b-4178-b82c-75f3609b7827">