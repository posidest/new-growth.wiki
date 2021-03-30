## Front End Routes

#### Login form  
``'/login'``  
  
#### Sign up form  
``'/signup'``  
   
#### User plants page  
``'/users/:id'``  
  
#### Individual plant page  
``'/plants/:id'``  
  
#### New Plant form  
``'/plants/new'``  

#### Care entry form  
``'/plants/:id/tend'``


***

## API routes

#### User profile page  
GET ``'/api/users/<int:user_id>'``
  
#### Show a user's plants  
GET ``'/api/plants/<int:user_id>'``
     
#### Individual plant page  
GET ``'/api/plants/<int:plant_id>'``
    
#### Add plant form  
GET ``'/api/plants/new'`` 
 
#### Add a new plant  
POST ``'/api/plants/new'`` 
 
#### Show care entries for a plant  
GET ``'/api/plants/<int:plant_id>/entries'``
    
#### Care entry form  
GET ``'/api/plants/<int:plant_id>/tend'`` 
 
#### Make care entry  
POST ``'/api/plants<int:plant_id>/tend'``  

#### Edit care entry  
PUT ``'/api/plants<int:plant_id>/tend'``  

#### Delete a plant  
DELETE ``'/api/plants<int:plant_id>'``  

#### Update a plant profile  
PUT ``'/api/plants<int:plant_id>'``  

#### Preview photos on upload  
POST ``'/api/images'`` 