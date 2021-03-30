## Front End Routes

#### Splash Page
``'/'``
- When a user is not logged in, there will be a beautiful background image as well as a brief introduction, logo, and login/sign up links
- A user can search for plants, even if they are not logged in or haven't signed up, just to get a feel for the site.  

#### Dashboard
``'/'``
- When a user is logged in, the '/' route will take them to their personalized dashboard.
- A user can see their personal information, their plants displayed in order by most recent entry with most recent pictures,and an option to add a new plant. 

#### Login form  
``'/login'``  
  
#### Sign up form  
``'/signup'``
- A user can upload an avatar and select their USDA growing zone. 
- A map will be available to assist them in selecting their zone.
   
#### User profile page  
``'/users/:id'``  
- A logged in user can view and edit their personal information  
- A user can view another user's profile page

#### Individual plant page  
``'/plants/:id'``
- A user can view a plant, it's profile, and all care entries made on the plant    
- A logged in user can make a care entry on a plant that is their own
- A logged in user can edit a care entry on a plant that is their own
- A logged in user can delete a care entry on a plant that is their own
- A logged in user can delete a plant that is their own
  
#### New Plant form  
``'/plants/new'``  
- A logged in user can add a new plant to their collection. 
- They can upload a photo and add a nickname for their plant.
- There will be a drop-down menu of common plant types to select as a plant profile.

#### Care entry form  
``'/plants/:id/tend'``
- A logged in user can add a care entry to a plant that is their own.
- This care entry will include check boxes for watering, fertilizing, and an optional progress pic upload field. 
- The care entry form will also include a location field. 

#### Plant Profiles
``'/plants/profile'``
- A user can see a list of common plant profiles organized by family

#### Individual Plant Profile 
``'/plants/profile/:id'``
- A user can view details of a single plant profile  


***

## API routes

#### User profile page  
GET ``'/api/users/<int:user_id>'``
  
#### Show a user's plants  
GET ``'/api/users/<int:user_id>/plants'``
     
#### Individual plant page  
GET ``'/api/users/<int:user_id>/plants/<int:plant_id>'``

#### Individual plant profile  
GET ``'/api/plants/<int:plant_id>'``

#### Plant Profiles  
GET ``'/api/plants'``  
 
#### Add a new plant  
POST ``'/api/users/<int:user_id>/plants/'`` 
 
#### Show care entries for a plant  
GET ``'/api/users/<int:user_id>/plants/<int:plant_id>/entries'``
 
#### Make care entry  
POST ``'/api/users/<int:user_id>/plants/<int:plant_id>/entries'``  

#### Edit care entry  
PUT ``'/api/users/<int:user_id>/plants/<int:plant_id>/entries/<int:entry_id>'``  

#### Delete a plant  
DELETE ``'/api/users/<int:user_id>/plants/<int:plant_id>'``  

#### Update a plant  
PUT ``'/api/users/<int:user_id>/plants/<int:plant_id>'``  

#### Preview photos on upload  
POST ``'/api/images'`` 

#### Preview avatar on upload  
POST ``'/api/images/avatar'``