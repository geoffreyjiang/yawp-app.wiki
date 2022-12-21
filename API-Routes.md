# Business
- Get all businesses 
    - GET: /api/biz
- Add a business 
    - POST: /api/biz
- Edit a business 
    - PUT: /api/biz/:id
- Delete a business 
    - DELETE: /api/biz/:id
- Get Business data by business's id 
    - GET: /api/biz/:id

# Reviews
- Create a Review for a Business based on the Business's id 
    - POST: /api/biz/:id/reviews
- Get all reviews for the business by the business's id 
    - GET: /api/biz/:id/reviews
- Get the review of the business by the review Id 
    - GET: /api/biz/:id/reviews/:id
- Edit a Review 
    - PUT: /api/biz/:id/reviews/:reviewId
- Delete a Review 
    - DELETE: /api/biz/:id/reviews/:reviewId

# Questions - partial
- Create a question for a business based on the Business's id 
    - POST: /api/biz/:id/questions
- Get all questions from the business by the business id 
    - GET: /api/biz/:id/questions
- Get a question from the business by the business id 
    - GET: /api/biz/:id/questions/:questionId
- Bonus - Edit a question 
    - PUT: /api/biz/:id/questions/:questionId
- Bonus- Delete a question 
    - DELETE: /api/biz/:id/questions/:questionId
- Bonus - add a reply to the question 
    - POST: /api/biz/:id/questions/:questionId

# Menu - partial
- Create a food menu for a business based on the Business's id 
    - POST: /api/biz/:id/menu
- Get all from items: 
    - GET: /api/biz/:id/menu
- Bonus - Edit the food menu 
    - PUT: /api/biz/:id/menu/:menuId