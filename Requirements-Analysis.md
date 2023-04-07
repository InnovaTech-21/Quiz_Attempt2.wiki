# High level Functional and Non-Functional Requirements 

## Functional Requirements 
Functional requirements define the basic system behaviour, they are what the system does or must not do and can be thought of in terms of how the system responds to inputs. Functional requirements for our quiz platform include:

### User Requirements 
All users will have the ability to:
* Register a new account
* Login to their existing account (details validated)
* Create a new password (if forgotten)
* Access to a hub/menu page
* Attempt quizzes
* Create quizzes (with categories)
* Share results of quizzes with friends 
* Rate quizzes
* Create groups for competitions 
* Logout 

### System Requirements
Since the application is web-based, it will be able to be used on all devices and all web browsers.

## Non-Functional Requirements 
Non-functional requirements are product propertied and focus on user expectations and do not affect the basic functionality of the system. Non-functional requirements for our system include:

### Performance
* Users must be able to switch between pages on the application promptly with the speed of their internet connection being the only bottleneck.
* Models should have a fast enough response time in order to still provide a good user experience.

### Reliability/Availability
* The server hosting the application should run without end (except for system maintenance) in order to make the application available at all times of the day, accommodating for all users across the world.

### Usability
* All buttons should be clearly visible in order to make functionality apparent.
* Colour schemes will be simple yet contrasting in order to not overwhelm the user but instead provide a visually appealing experience.

### Security
* Only users with authenticated login credentials can sign in.
* User passwords must be encrypted.

### Scalability 
* The application should be scalable in order to support many users.
* It must be able to support many users training their models simultaneously.