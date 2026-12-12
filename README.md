# microsoft365-managing-users-groups-roles-and-permissions
<p align="center">
<img width="540" height="260" alt="Microsoft-Office-365-Logo-2020-present-2075931475" src="https://github.com/user-attachments/assets/8e95c579-16a3-4238-9044-ad1668c0b7b4" />

</p>


In this tutorial I will be showcasing managing active users, groups, and roles/permissions  .




<h2>Environments and Technologies Used</h2>

- Microsoft 365 Admin Center
  
 Microsoft 365 is a collection of programs and online services from Microsoft that helps you create documents, manage email, communicate, store files, and work with others.

Think of it as an all-in-one productivity package for your computer, tablet, or phone.


<h2>Operating Systems Used </h2>

- Garuda Linux 

<h2>Microsoft 365 Objectives</h2>

- Manage Active Users
- Manage Groups
- Manage Roles and Permissions

<h2>Logging in to Microsoft365</h2>

<p>
<img width="1909" height="996" alt="first-logging-in-to-microsoft365" src="https://github.com/user-attachments/assets/ae64c043-a22a-4635-adfd-95bbc1e24092" />

</p>

<p>
So the scenario is I just got to work as a Tier 1 Help Desk employee. One of the common environments to be working in at this level is Microsoft365. To go there I can just type this in to the browser search bar "https://admin.cloud.microsoft". That would bring you to a Microsoft login portal. You would type in your username and password to login. For security purposes, I won't show my info. Once logged in, you get brought to the "Microsoft 365 Admin Center" homepage as you can see in the screenshot. The first thing I want to do is create a new user. I'll show that next.
</p>

<h2>Managing Active Users</h2>

<p>
  <img width="1920" height="1004" alt="active-users-screen-microsoft365" src="https://github.com/user-attachments/assets/ed9151d4-d79f-4e3b-b084-26755557187b" />

</p>

<p>
  So, it's worth mentioning, in order to understand the Microsoft 365 admin center, we need to talk about on-premises infrastructure and cloud infrastructure. In this scenario, let's say the company I'm working at has their infrastructure in the cloud. In that case, adding a user can be done directly in Microsoft365. Let's say, however, that the company has on-premises infrastructure though. In that scenario, you could also head over to Microsoft Active Directory and add a user there. It's quite common for businesses to have hybrid environments where you could configure user settings in an on-premises environment like Active Directory then whatever was configured would sync up to Microsoft365. 

  In this case though, the scenario is that the company has cloud infrastructure which is why I'm doing a home-lab in Microsoft365 in this example.

  Okay, so to create a user in Microsoft365; once you're in the home-screen there's a menu at the left side of the screen. You click Users and that will open a little drop down menu. From there you click Active Users. 

  That will bring up the Active Users screen. Once on this screen you can execute a few actions, some of which include: adding a user, adding multiple users at once, deleting a user, and resetting passwords for users to name a few. I'll be adding a user. Let's say in this example I'm creating a new user account for a new employee that has been hired.
</p>

<p>
  <img width="1918" height="1001" alt="creating-user-in-microsoft365-pt1" src="https://github.com/user-attachments/assets/f5227e62-f616-4db3-9b76-98a87ab5749d" />

</p>

<p>
  Here at the top of the screen I've clicked "Add a User". This is the first screen that pops up. So here I'm filling out basic info like first name, last name, and the username to login. I've unchecked the box that says "Automatically create a password" and I'm manually creating a password, which would be given to the new hire in a secure fashion. I've also made sure the box that says "Require this user to change password at next login" is checked. You want the new employee to create their own password when they next login. 

  Then I'll click "Next".
</p>

<p>
  <img width="1920" height="996" alt="creating-user-in-microsoft365-pt2" src="https://github.com/user-attachments/assets/4959127b-10c9-4f99-b01e-43ee455a8465" />

</p>

<p>
  This is the licenses page. This is worth mentioning:

  In Microsoft 365, a license is a subscription or entitlement that gives a user permission to access and use specific Microsoft services and applications.

Think of a license as a key that unlocks Microsoft 365 features for a user. A license may give a user access to Microsoft Teams, Excel, Powerpoint, etc. 

In this example, I have no licenses so will not assign any licenses, but in a real business environment you would ideally assign licenses to users.

After this, I'll click "Next".
</p>

<p>
  <img width="1920" height="997" alt="creating-user-in-microsoft365-pt3" src="https://github.com/user-attachments/assets/b291d1fb-d60b-41c2-ba4b-ec0ef52c147d" />

</p>

<p>
  <img width="1920" height="998" alt="creating-user-in-microsoft365-pt4" src="https://github.com/user-attachments/assets/6f8d359e-3f4c-41fa-86fb-d404621a43fb" />

</p>

<p>
  In these two screenshots I'm on the next screen. You can add some more information to this user like their job title, department they work in, their address, phone number etc.

  You can also configure the user to have more of an admin role or keep as a normal user. I'll keep them as a normal user and I won't be making any changes on this screen. 

  Now I'll click "Next".
</p>

<p>
  <img width="1920" height="997" alt="creating-user-m365-last-screen" src="https://github.com/user-attachments/assets/c520054c-3633-4b27-8b85-d01c38ed89f4" />

</p>

<p>
  Here I'm on the Review and Finish screen, you can review all the info of the user and make any changes if needed.

  Everything looks good, so I'll click "Finish Adding".
</p>

<p>
  <img width="1920" height="1000" alt="creating-user-johndoe-added-to-active-users" src="https://github.com/user-attachments/assets/4a5b78b6-0ba3-489c-9a77-6093fc751166" />

</p>

<p>
  This is the final screen that pops up in creating a new user account. It's basically just confirming that you've successfully created a new user. Make sure you remember the username and password to give to the new employee! From here you can close this screen. The new user John Doe should show up in the Active Users list.
</p>

<p>
  <img width="1920" height="1000" alt="johndoe-created" src="https://github.com/user-attachments/assets/31cd357e-c5f3-4d82-8fd4-b60b6412725c" />

</p>

<p>
  You can see John Doe is now listed in the Active Users list!
</p>

<p>
  <img width="1920" height="999" alt="johndoe-config-menu" src="https://github.com/user-attachments/assets/8dcb312f-9e4d-4306-98f2-fd91f12e5da8" />

</p>

<p>
  Here you can see I've specifically clicked on John Doe and you can see a pop up where you can, again, do some configuring for that user such as resetting the password if they forgot their password and can't sign. Again though, in this scenario the company has cloud infrastructure. If this was a hybrid environment, you would reset passwords or configure settings in Active Directory then sync up.  
</p>

<p>
  <img width="1920" height="998" alt="johndoe-forgot-password-" src="https://github.com/user-attachments/assets/6925ba5e-13dd-4e84-bbe9-946e4ef9467a" />

</p>

<p>
  Here for example, let's say John Doe forgot his password. All I have to do is click "Reset Password". From there a pop-up screen shows up. I'll manually create another password and provide that password to John Doe again in a secure fashion. I'll make sure I check the box that says "Change password at next login". Next time John Doe logs in he'll have to create a new password.
</p>

<h2>
Managing Groups
</h2>
