# Account Page

The "My Account" page can be accessed by authenticated users by clicking on the user's EID in the navigation bar, and selecting "My Account" in the dropdown that appears.

This page is used for maintaining and updating information about a user's profile, and displays basic account security information, and allows the user to change some account metadata.

>**Note:** A user cannot change their EID in the system as this is a EID given by the University. Furthermore, a user does not have the ability to delete his/her own account as the department still needs to retain information about users, even after graduation.

## My Account Information

**UT EID:** User's unique ID given by the University  
**Created:** The date and time that the user created the account  
**Last Seen:** The date and time that the user last logged in

## Update Name

The user may view and update their first and last name. This name is used for display purposes.

| Field | Description | Type | Max Length |
| --- | --- | --- | --- |
| First Name | The user's given name | text | 30 |
| Last Name | The user's surname | text | 150 |

## Change Email

The user may view and update the email address associated with their account. This email is used for contacting the user or sending notifications (not yet implemented).

| Field | Description | Type | Max Length |
| --- | --- | --- | --- |
| Email | The user's preferred email address | email | n/a |

## Change Password

The user may view and update the password used to authenticate with their account.

>**Note:** This password is only for this site, and should not be the same as the user's password for University systems.

| Field | Description | Type | Max Length |
| --- | --- | --- | --- |
| Password | The user's website account password | password | n/a |
