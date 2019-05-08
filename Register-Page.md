# Register Page

The "Register" page can be accessed via the "Register" button on the "Sign In" page. 

This page is used for creating a new website account for a user. 

## UT EID

>**Note:** A user cannot change their EID in the system as this is a EID given by the University. Furthermore, a user does not have the ability to delete his/her own account as the department still needs to retain information about users, even after graduation. If a user creates an account and miss-typed the EID, please contact the site administrator or the advisors.

| Field | Description | Type | Max Length |
| --- | --- | --- | --- |
| EID | The user's website account EID | text | n/a |

## Email

The email account that will be associated with the account. This email is used for contacting the user or sending notifications (not yet implemented).

| Field | Description | Type | Max Length |
| --- | --- | --- | --- |
| Email | The user's email address | email | n/a |

## Name

The user's first and last name to be used for display purposes.

| Field | Description | Type | Max Length |
| --- | --- | --- | --- |
| First Name | The user's given name | text | 30 |
| Last Name | The user's surname | text | 150 |

The user create a password used to authenticate with the account.

>**Note:** This password is only for this site, and should not be the same as the user's password for University systems.

| Field | Description | Type | Max Length |
| --- | --- | --- | --- |
| Password | The user's website account password | password | n/a |
