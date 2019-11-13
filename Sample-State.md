```js
{
       entities: {
	    users: {
		1: { 
		   id: 1,
		   email: "kelly@gmail.com",
		   firstName: "Kelly",
		   lastName: "Ku"
	        },
		2: {
		   id: 2,
		   email: "jihye@gmail.com",
		   firstName: "Jihye",
		   lastName: "Ku"
		}
	     },
             products: {
		1: { 
		   id: 1, 
		   category: ‘skin’,
		   subCategory: ‘hydrate’,
		   skinConcern: ‘mature’
		},
		2: { 
		   id: 2,
		   name: ‘classic conditioner’,
		   category: ‘hair’,
		   subCategory: ‘condition’,
		   hairType: ‘normal’,
		   scalpType: ‘normal’
		},
		3: { 
		   id: 3,
		   category: ‘fragrance’,
		   subCategory: ‘tacit’
		}
	     },
             cartItems: {
		1: { 
		   id: 1,
		   userId: 1,
		   productId: 1,
		   quantity: 2,
 		},
		2: { 
		   id: 2,
		   userId: 2,
		   productId: 1,
		   quantity: 5,
 		}	
	     },
	ui: {
	  loading: true/false
	     },
       errors: {
          login: [“Incorrect username/password”]
	     },
       session: {
          session: { currentUserId: 1 }
       }
}
```