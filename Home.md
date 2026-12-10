GAA Jersey Finder – User Guide

1. Introduction

GAA Jersey Finder is a web application that allows users to browse, search and save GAA jerseys from different counties across Ireland. Users can also order a Mystery Jersey based on their own preferences.

2. Login Page

When the application opens, the user is presented with a login page. The user can enter an email address and password and click Login to access the homepage.

The login page is a demonstration interface and does not require a registered account.

Insert Login Page Screenshot Here

3. Homepage

The homepage introduces the application and displays a selection of featured GAA jerseys.

The navigation bar allows users to access Home, Browse, My Jerseys, Mystery and Logout.

Insert Homepage Screenshot Here

4. Browse Jerseys

The Browse page displays the available GAA jerseys stored in the MongoDB database.

Users can search for a particular county or filter the results by Home and Away jerseys.

Each jersey displays an image, county name, jersey type, size selection and price. The price changes depending on the selected size.

To save a jersey, the user clicks the Add Jersey button.

Insert Browse Jerseys Screenshot Here

5. My Jerseys

The My Jerseys page displays all saved jerseys and mystery orders.

Users can view their selected jersey, size and price. They can also remove a jersey by clicking the Remove Jersey button.

When a jersey is removed, the corresponding record is deleted from MongoDB.

Insert My Jerseys Screenshot Here

6. Mystery Jersey

The Mystery Jersey page allows users to order a surprise GAA jersey.

The user selects:

Jersey size

Preferred province

Home or Away jersey

County to avoid

Maximum budget

Once the user has selected their preferences, they click Order Mystery Jersey.

The order is saved and displayed on the My Jerseys page without revealing the selected county.

Insert Mystery Jersey Screenshot Here

7. Project Innovation

The main innovation in my project is the Mystery Jersey feature.

I wanted to create something different from a standard jersey catalogue. This feature gives users the excitement of receiving a surprise jersey while still allowing them to control their preferences and budget.

The backend uses MongoDB queries to filter the available jerseys based on the user's selections.

A random jersey is selected from the matching results using Math.random(). The selected jersey is then stored in the Mystery Orders collection.

The identity of the jersey is not returned to the frontend, allowing it to remain a surprise.

This feature demonstrates:

Database querying

Conditional filtering

Random selection

Client-server communication

Storing and retrieving data

Dynamic user interaction

8. Logout

The user can click Logout in the navigation bar to return to the login page.

9. References

Technical Resources

https://react.dev/

https://nodejs.org/

https://expressjs.com/

https://www.mongodb.com/

https://mongoosejs.com/

https://axios-http.com/

https://vite.dev/

Image Resources

GAA jersey images: Add original website sources.

Stadium background: Add original image source.

GAA Jersey Finder logo: Generated using ChatGPT.

10. Developer

Student Number: G00433295

Data Representation

ATU Galway

2026
<img width="1912" height="935" alt="image" src="https://github.com/user-attachments/assets/6810f9d4-10aa-4cce-a82c-dae1f8ea27f2" />
<img width="1894" height="1273" alt="image" src="https://github.com/user-attachments/assets/bef811fc-c616-4172-9176-b90f3689f064" />
<img width="1042" height="59" alt="image" src="https://github.com/user-attachments/assets/3e22431f-f5df-4657-9dfd-89621eaefd9d" />
<img width="1344" height="694" alt="image" src="https://github.com/user-attachments/assets/9da3a8b0-772d-4b4b-82ed-8b77a3f08168" />
<img width="1046" height="662" alt="image" src="https://github.com/user-attachments/assets/3f9b9b20-a33f-47b2-afa1-610b9539eeff" />

- GAA jersey images: https://www.oneills.com/

