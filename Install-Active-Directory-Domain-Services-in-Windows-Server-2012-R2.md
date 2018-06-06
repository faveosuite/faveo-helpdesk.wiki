# Introduction

This document will list on how to install **Active Directory Domain Services in Windows Server 2012 R2**


**Step1:** Open the Dashboard in the Server Manager, and click on the Add roles and features links from right hand side panel of the screen

![step1](https://www.faveohelpdesk.com/user-manual/images/Windows-ADDS-installation/Installation-of-SP2013-part-2-picture-1-1024x515.jpg)

**Step2:** You should be able to see Add Roles and Features Wizard screen. Check the Skip this page by Default check box and press Next button

![step2](https://www.faveohelpdesk.com/user-manual/images/Windows-ADDS-installation/Installation-of-SP2013-part-2-picture-2.jpg)

**Step3:** You will be asked for select the Installation in this screen, Click on “Role-based or feature-based Installation” and press Next button

![step3](https://www.faveohelpdesk.com/user-manual/images/Windows-ADDS-installation/Installation-of-SP2013-part-2-picture-3.jpg)

**Step4:** In the following screen, you will be asked to select a destination server from the server pool and press Next button

![step4](https://www.faveohelpdesk.com/user-manual/images/Windows-ADDS-installation/Installation-of-SP2013-part-2-picture-4.jpg)

**Step5:** On the Select Server screen, Select the role Active Directory Domain Services. Once you selected the role, you will be promoted to install the prerequisites. Check the Include management tools(If applicable) check box and press Add Features button

![step5](https://www.faveohelpdesk.com/user-manual/images/Windows-ADDS-installation/Installation-of-SP2013-part-2-picture-5.jpg)

**Step6:** Now, you have installed all the prerequisites for Active Directory. Select the additional Roles and Features if required. Press Next button to continue

![step6](https://www.faveohelpdesk.com/user-manual/images/Windows-ADDS-installation/Installation-of-SP2013-part-2-picture-6.jpg)

**Step7:** The following screen has information about how Active Directory Domain Services will be installed. Press Next-button to continue

![step7](https://www.faveohelpdesk.com/user-manual/images/Windows-ADDS-installation/Installation-of-SP2013-part-2-picture-7.jpg)

**Step8:** The next screen in Add Roles and Features Wizard is Confirm Installation Selections Screen. Click the Restart the destination server automatically if required. and Click on Install button

![step8](https://www.faveohelpdesk.com/user-manual/images/Windows-ADDS-installation/Installation-of-SP2013-part-2-picture-8.jpg)


![step8-2](https://www.faveohelpdesk.com/user-manual/images/Windows-ADDS-installation/Installation-of-SP2013-part-2-picture-8b.jpg)


**Step9:** Now, Installation process will be started. It takes several minutes to complete

![step9](https://www.faveohelpdesk.com/user-manual/images/Windows-ADDS-installation/Installation-of-SP2013-part-2-picture-9.jpg)

**Step10:** Once, Active Directory Domain Service is installed. you can see the installation results in the screen. Click on Promote this server to a domain controller to lunch the Active Directory Domain Services configured wizard

![step10](https://www.faveohelpdesk.com/user-manual/images/Windows-ADDS-installation/Installation-of-SP2013-part-2-picture-10.jpg)

**Step11:** You should be able to see the Deployment Configuration screen. Select the Add new a Forest radio button and provide Root domain name in the text box. Press Next button to continue

![step11](https://www.faveohelpdesk.com/user-manual/images/Windows-ADDS-installation/Installation-of-SP2013-part-2-picture-11.jpg)


**Step12:** The next screen is the Domain Controller Options screen. Enter the Password of your choice in Password and Confirm password fields and Keep other settings on default. Press Next button to continue

![step12](https://www.faveohelpdesk.com/user-manual/images/Windows-ADDS-installation/Installation-of-SP2013-part-2-picture-12.jpg)

**Step13:** You will be prompted with warning on DNS Option screen of the Active Directory Domain Services Configuration Wizard. Here, you don’t need to do anything. Just press Next button to continue

![step13](https://www.faveohelpdesk.com/user-manual/images/Windows-ADDS-installation/Installation-of-SP2013-part-2-picture-13.jpg)

**Step14:** In the following Additional Option screen, you will be asked to verify the your NetBIOS domain name

![step14](https://www.faveohelpdesk.com/user-manual/images/Windows-ADDS-installation/Installation-of-SP2013-part-2-picture-14.jpg)

**Step15:** On the Paths screen , you can leave all the settings as is it and press Next button to continue

![step15](https://www.faveohelpdesk.com/user-manual/images/Windows-ADDS-installation/Installation-of-SP2013-part-2-picture-15.jpg)

**Step16:** Now, you will get Review Options screen that shows the wizard settings you have selected. Press Next button to Continue

![step16](https://www.faveohelpdesk.com/user-manual/images/Windows-ADDS-installation/Installation-of-SP2013-part-2-picture-16.jpg)

**Step17:** You will be landed on Prerequisites Check screen. This takes several minutes to complete the check. once, test is completed. Press the Install button

![step17](https://www.faveohelpdesk.com/user-manual/images/Windows-ADDS-installation/Installation-of-SP2013-part-2-picture-17.jpg)

**Step18:** Now, you are on last screen of the Active Directory Domain Services Configuration Wizard. This Installation screens shows the installation progress. Once, Installation is completed, your server will be restarted automatically

![step18](https://www.faveohelpdesk.com/user-manual/images/Windows-ADDS-installation/Installation-of-SP2013-part-2-picture-18.jpg)

**Step19:** After, your system restarted. you should be able to able to login with in domain using the Domain credentials ex. Domain\UserName 

**Step20:** Now, you can use the Active directory Users and Computers administrator tool to create the users and groups

![step20](https://www.faveohelpdesk.com/user-manual/images/Windows-ADDS-installation/Installation-of-SP2013-part-2-picture-20-1024x515.jpg)

**Step21:** Verify all the domain details by browsing the Node of Users Folder in Left panel of the screen


# Creating Organizational Unit and users

**Step1:** Open applications of your server and select Active Directory Users and Computers

![step1.1](https://www.faveohelpdesk.com/user-manual/images/Windows-ADDS-installation/adds1.jpg)

Step2: Click on the create “Organizational Unit icon”

![step2.2](https://www.faveohelpdesk.com/user-manual/images/Windows-ADDS-installation/adds2organisation.jpg)

Step3: Provide the name of Organizational Unit

![step3.3](https://www.faveohelpdesk.com/user-manual/images/Windows-ADDS-installation/adds3.jpg)

![step3.3.3](https://www.faveohelpdesk.com/user-manual/images/Windows-ADDS-installation/adds5.jpg)

Step4: Click on the created organizational unit and then click on create “User icon”

![step4.4](https://www.faveohelpdesk.com/user-manual/images/Windows-ADDS-installation/adusercreation.jpg)

Step5: Fill all details and click "Next"

![step5.5](https://www.faveohelpdesk.com/user-manual/images/Windows-ADDS-installation/adds7.jpg)

![step 5.5.5](https://www.faveohelpdesk.com/user-manual/images/Windows-ADDS-installation/adds8.jpg)

Step6: Right click on User name and select “Properties” and fill all the information of the user.

![step6.6](https://www.faveohelpdesk.com/user-manual/images/Windows-ADDS-installation/userpropertiesad.jpg)

![step6.6.6](https://www.faveohelpdesk.com/user-manual/images/Windows-ADDS-installation/userpropertiesad2.jpg)


Once you are completed with this you can start configuring LDAP with Faveo

[How to Configure LDAP with faveo](https://github.com/ladybirdweb/faveo-helpdesk/wiki/Configuring-LDAP-Authentication-for-Faveo)

