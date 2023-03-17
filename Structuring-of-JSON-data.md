# General workflow
The workflow between the front-end and back-end follows a page-by-page completion idea for creating the JSON data.

## Detailed workflow
As each member of the front-end team work on a particular page's design implementation, they need to keep in mind what data that particular page will contain. After finished the implementation of that page, they need to provide a detailed description to the back-end team of what data they need to populate the page. This description will then be discussed between the front-end team and the back-end team. The back-end team will then be able to go and implement the API's data models to contain the data according to the description provided for them. Finally, the back-end team can present this JSON data to the front-end team, to confirm whether that JSON data fits the description for the particular page.

## Example:
The front-end team wants JSON data for the profile page of the user. The data should contain the following about the user:
* Username
* Friend count
* Memory count
* Profile photo url

After discussing the details, the back-end team go an create the JSON data model for this data. They then present the following:
```
// JSON object for user details on the user profile page
{
   "username" : "@Someone",
   "friendCount" : 10,
   "memoryCount" : 10,
   "photoURL" : "https://a-photo-url.com"
}
```
Now both teams will discuss this JSON data to confirm if this is what the front-end team wanted. If it's not, they discuss the changes to be made, else the front-end team can go and use this data to populate the page's contents.