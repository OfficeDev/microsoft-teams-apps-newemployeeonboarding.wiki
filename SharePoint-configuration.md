## Go to below URL to do site provisioning:

[https://lookbook.microsoft.com/details/75e60a32-9849-4ed4-b83e-b2b08983ad19](https://lookbook.microsoft.com/details/75e60a32-9849-4ed4-b83e-b2b08983ad19)  
* Login with your tenant admin credentials.

![sharepoint_overview](https://github.com/OfficeDev/microsoft-teams-apps-newemployeeonboarding/wiki/images/Sharepoint_Image1.PNG)

* Click on “Add to your tenant” button.

![sharepoint_addtenant](https://github.com/OfficeDev/microsoft-teams-apps-newemployeeonboarding/wiki/images/Sharepoint_Image2.PNG)

![sharepoint_addtenant](https://github.com/OfficeDev/microsoft-teams-apps-newemployeeonboarding/wiki/images/Sharepoint_Image3.PNG)

* Provide above details & click on **Provision** button.

![sharepoint_provision](https://github.com/OfficeDev/microsoft-teams-apps-newemployeeonboarding/wiki/images/Sharepoint_Image4.PNG)

![sharepoint_provision](https://github.com/OfficeDev/microsoft-teams-apps-newemployeeonboarding/wiki/images/Sharepoint_Image5.PNG)

![sharepoint_provision](https://github.com/OfficeDev/microsoft-teams-apps-newemployeeonboarding/wiki/images/Sharepoint_Image6.PNG)

![sharepoint_provision](https://github.com/OfficeDev/microsoft-teams-apps-newemployeeonboarding/wiki/images/Sharepoint_Image7.PNG)

We recommend that you copy site name and tenant name from onboarding hub URL. for eg: https://m365x998017.sharepoint.com/sites/NewEmployeeOnboarding sitename refers to "NewEmployeeOnboarding" and tenant name will be "m365x998017.sharepoint.com", using an application like Notepad. We will need these values later for ARM deployment.

![sharepoint_provision](https://github.com/OfficeDev/microsoft-teams-apps-newemployeeonboarding/wiki/images/Sharepoint_Image8.PNG)

![sharepoint_provision](https://github.com/OfficeDev/microsoft-teams-apps-newemployeeonboarding/wiki/images/Sharepoint_Image9.PNG)

To get introduction question list and new hire checklist name, Go to site contents and copy the list names **New hire checklist** as "New hire check list name" and **NewHireQuestionnaire** as "New hire question list name" into Notepad.

![sharepoint_home](https://github.com/OfficeDev/microsoft-teams-apps-newemployeeonboarding/wiki/images/Sharepoint_Image13.PNG)

* Configure new hire introduction questions:

![sharepoint_addquestion](https://github.com/OfficeDev/microsoft-teams-apps-newemployeeonboarding/wiki/images/Sharepoint_Image16.PNG)

![sharepoint_addquestion](https://github.com/OfficeDev/microsoft-teams-apps-newemployeeonboarding/wiki/images/Sharepoint_Image17.PNG)

* New hire checklist content:

![sharepoint_content](https://github.com/OfficeDev/microsoft-teams-apps-newemployeeonboarding/wiki/images/Sharepoint_Image18.PNG)

We recommend that you copy **New hire checklist content URL** as "Complete learning plan URL" value into a text file, using an application like Notepad. We will need these values later for ARM deployment.

![sharepoint_content](https://github.com/OfficeDev/microsoft-teams-apps-newemployeeonboarding/wiki/images/Sharepoint_Image19.PNG)

Note: Make sure the site list **New hire checklist** contains below columns & column names should also be same:  
  
**1) Title  
2) Task name  
3) Complete by  
4) Notes  
5) Resource  
6) Link  
7) Task image**

If not visible any of the column names Go to Add column & **Show/hide columns** section.

![sharepoint_task](https://github.com/OfficeDev/microsoft-teams-apps-newemployeeonboarding/wiki/images/Sharepoint_Image20.PNG)

Select columns and click on Apply button to show all the columns.

![sharepoint_task](https://github.com/OfficeDev/microsoft-teams-apps-newemployeeonboarding/wiki/images/Sharepoint_Image21.PNG)

Your column will be added to the list like below:

![sharepoint_task](https://github.com/OfficeDev/microsoft-teams-apps-newemployeeonboarding/wiki/images/Sharepoint_Image22.PNG)

## Add new content to the list:

* Click on **New** button to add item to the list like below:

![sharepoint_newcolumn](https://github.com/OfficeDev/microsoft-teams-apps-newemployeeonboarding/wiki/images/Sharepoint_Image23.PNG)

* Provide the Task image column URL:

 a) Go to documents folder & click on any uploaded image.

 ![sharepoint_upload](https://github.com/OfficeDev/microsoft-teams-apps-newemployeeonboarding/wiki/images/Sharepoint_Image24.PNG)

 b) Click on View original & copy the content URL & provide it’s value in Task image column while adding the item in list:

![sharepoint_upload](https://github.com/OfficeDev/microsoft-teams-apps-newemployeeonboarding/wiki/images/Sharepoint_Image25.PNG)

## Add Resource Link value in "Link" column.

Copy the document link URL like .pdf/.png from Documents folder if not uploaded any file before follow below step to add files to document & put it in **Link** column  
After filling the details, click on “Save” button.

**Upload files:**

![sharepoint_upload](https://github.com/OfficeDev/microsoft-teams-apps-newemployeeonboarding/wiki/images/Sharepoint_Image26.PNG)

* Click on upload button to upload the images or documents:

![sharepoint_upload](https://github.com/OfficeDev/microsoft-teams-apps-newemployeeonboarding/wiki/images/Sharepoint_Image27.PNG)

* Browse & upload the files:

![sharepoint_upload](https://github.com/OfficeDev/microsoft-teams-apps-newemployeeonboarding/wiki/images/Sharepoint_Image28.PNG)