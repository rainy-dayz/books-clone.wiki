Frontend Routes: 
- Landing Page: "/"
- Carts: "/carts"
- Servers: "/genres/:genreId"
- Single Server: "/books/:bookId"


Backend Routes:

Auth Routes: '/api/auth'
- Authenticate:'/'
- Login: '/login'
- Logout: '/logout'
- Sign up: '/signup'
- Unauthorized:'/unauthorized'

User Routes: '/api/users'
- Login:'/'
- User:'/<int:id>'

Books Routes: '/api/books'
- Books:'/'
- Single Book:'/<int:id>'

Genre Routes: '/api/genres'
- Genres:'/'
- Single Genre:'/<int:id>'

Cart Routes: '/api/carts'
- Cart:'/user_cart'
- Single Order:'/<int:cartId>'
- Create Order:'/<int:userId>/<int:bookId>'
- Edit Cart:'/edit/<int:cartId>'
- Delete Single Cart:'/delete/<int:cartId>'

Review Routes: '/api/reviews'
- Reviews:'/<int:bookId>'
- Delete Review:'/delete/<int:reviewId>'
- Create Review:'/<int:userId>/<int:bookId>'
- Edit Review:'/edit/<int:reviewId>'
- Single Review:'/<int:reviewId>'

