## FRONT END ROUTES

Login form - '/login'  
Sign up form - '/signup'   
User plants page - '/users/:id'  
Individual plant page - '/plants/:id'  
New Plant form - '/plants/new'
Care entry form - '/plants/:id/tend'


***

## API routes

Login form - GET '/api/auth/login'  
Login user - POST '/api/auth/login'  
Sign up form - GET '/api/auth/signup'  
Sign up user - POST '/api/auth/signup'  
User plants page - GET '/api/users/:id'  
Individual plant page - GET '/api/plants/:id'  
Add plant form - GET '/api/plants/new'  
Add a new plant - POST '/api/plants/new'  
Show care entries for a plant - GET '/api/plants/:id/entries'  
Care entry form - GET '/api/plants/:id/tend'  
Make care entry - POST '/api/plants:id/tend'  
Delete a plant - DELETE '/api/plants:id'  
Update a plant profile - PATCH '/api/plants:id'  
Preview photos on upload - POST '/api/images 