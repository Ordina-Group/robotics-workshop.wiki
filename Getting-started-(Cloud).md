# Prerequisites
For developing Azure functions we recommend using [Visual Studio Code](https://code.visualstudio.com) with the [Azure Functions](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azurefunctions) or the [Azure Tools](https://marketplace.visualstudio.com/items?itemName=ms-vscode.vscode-node-azure-pack) extension installed

![Screenshot 2022-09-16 at 12 13 42](https://user-images.githubusercontent.com/21951794/190616495-d284e1ad-e0ad-4dd2-bac4-353903edd109.png)

# Create Azure Function
For detailed instruction on how to create an Azure Function have a look at the [Documentation](https://docs.microsoft.com/en-us/azure/azure-functions/functions-develop-vs-code)

* Open the command palette and run the "Azure Functions: Create Function…" command

  ![Screenshot 2022-09-16 at 12 08 51](https://user-images.githubusercontent.com/21951794/190615730-79fa33bc-d265-457e-9b80-e3ec65b8bcd7.png)

* In the next dialog pick the programming language of your choice

  ![Screenshot 2022-09-16 at 12 09 00](https://user-images.githubusercontent.com/21951794/190615838-9b28a6b8-1222-4739-91d1-8aa18fc0a0bb.png)

* When asked which template to use select "HTTP trigger"

  ![Screenshot 2022-09-16 at 12 09 13](https://user-images.githubusercontent.com/21951794/190615876-f016d1c8-f867-45b7-af5c-6fb3731adb3b.png)

* Give your function a name

  ![Screenshot 2022-09-16 at 12 10 53](https://user-images.githubusercontent.com/21951794/190616009-287136ad-14fc-4594-b178-072044fa1724.png)

* Pick function for authorisation level

  ![Screenshot 2022-09-16 at 12 11 02](https://user-images.githubusercontent.com/21951794/190616120-0850c9ca-1652-4312-8c6c-77455313bcd0.png)

* You now have an example function ready to deploy

  ![Screenshot 2022-09-16 at 12 17 41](https://user-images.githubusercontent.com/21951794/190617474-0f35f855-7e3e-4dff-baa0-bbd53c53897b.png)

# Create Azure Function App

WIP...

# Deploy Azure Function

When the "HTTP trigger" action is created you are now able to deploy it.

* Make sure you've created a new Azure Function App with the preferred stack (see previous section).

* In VSCode go to the "Azure" section (make sure you have the correct extensions installed). In here you can click on the Deploy button and then click on "Deploy to Function App..."

  ![Screenshot 2022-09-16 at 12 25 00](https://user-images.githubusercontent.com/21951794/190619033-2b90c0ca-b38b-4553-8135-f6734f686e5c.png)

* Choose the correct Azure Subscription: "Ordina NL Codestar – Robotics Workshop"

  ![Screenshot 2022-09-16 at 12 28 57](https://user-images.githubusercontent.com/21951794/190619364-1cdfeaee-4bc0-42f8-aa08-1e20cfbfcabb.png)

* Choose the correct Function App (Resource) that you've created in one of the previous steps

  <img width="619" alt="Screenshot 2022-09-20 at 15 13 06" src="https://user-images.githubusercontent.com/21951794/191267327-13d8473d-db54-43a7-82e6-aa6cd148888f.png">

* Click "Deploy" on the alert that pops up

  <img width="278" alt="Screenshot 2022-09-20 at 15 13 16" src="https://user-images.githubusercontent.com/21951794/191267579-04de99d6-c53c-401d-be89-cbfe74c2391b.png">

* If all goes well your Function App will be deployed. You can follow the progress in the logging.


# Test Azure Function
Since testing locally requires quite some setup the easiest way to test is by deploying the function to Azure and calling it locally via the command line or for example Postman.

# Example implementation
See [this Github Repo](https://github.com/OrdinaNederland/robotics-functions) for an example implementation in TypeScript.

An example POST command to the game server can be found here: https://github.com/OrdinaNederland/robotics-functions/blob/main/robotics-picture-validation/src/game-server.ts.