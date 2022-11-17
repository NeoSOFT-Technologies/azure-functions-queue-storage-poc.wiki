### Publish Azure Function to Azure

Visual Studio can publish your local project to Azure. Before you can publish your project, you must have a function app in your Azure subscription. If you don't already have a function app in Azure, Visual Studio publishing creates one for you the first time you publish your project.

**Steps:**

1. In Solution Explorer, right-click the project and select Publish. In Target, select Azure then Next.
<img src="https://user-images.githubusercontent.com/92164758/202422986-3a80e332-3d11-463a-a4ba-37e47e3a40c2.png" width="800" height="400" />

2. Select Azure Function App (Windows) for the Specific target, which creates a function app that runs on Windows, and then select Next.
<img src="https://user-images.githubusercontent.com/92164758/202423133-b75250a0-c72d-40db-9235-0c7b71d024f2.png" width="800" height="400" />

3. In the Function Instance, choose Create a new Azure Function...
<img src="https://user-images.githubusercontent.com/92164758/202423278-510b103c-050c-435d-805d-f61e88df45f2.png" width="800" height="400" />

4. Create a new instance using the values specified in the following table:
<img src="https://user-images.githubusercontent.com/92164758/202424444-6ceae8c7-e8eb-4120-abe2-9a5a288e1a7f.png" width="800" height="500" />
<img src="https://user-images.githubusercontent.com/92164758/202426594-ff58f36b-f263-4e2a-a18a-561326f02eee.png" width="800" height="500" />

5. Select Create to create a function app and its related resources in Azure. The status of resource creation is shown in the lower-left of the window.

6. In the Functions instance, make sure that the Run from package file is checked. Your function app is deployed using Zip Deploy with Run-From-Package mode enabled. Zip Deploy is the recommended deployment method for your functions project resulting in better performance.
<img src="https://user-images.githubusercontent.com/92164758/202427064-6b905cac-f3d9-4713-b0fe-2df38a63260a.png" width="800" height="400" />

7. Select Finish, and on the Publish page, select Publish to deploy the package containing your project files to your new function app in Azure. After the deployment completes, the root URL of the function app in Azure is shown in the Publish tab.

8. In the Publish tab, in the Hosting section, choose Open in Azure portal. This opens the new function app Azure resource in the Azure portal.
<img src="https://user-images.githubusercontent.com/92164758/202427392-48c479d6-6507-4c8c-ac26-b216158dfc75.png" width="800" height="400" />

### Your Function App is deployed successfully, verify it from Azure Portal and by triggering it.


