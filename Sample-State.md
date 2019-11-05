```js
{
       entities: {
	    users: {
		1: { 
		   id: 1,
		   email: "kelly@gmail.com",
		   first_name: "Kelly",
		   last_name: "Ku"
	        },
		2: {
		   id: 2,
		   email: "jihye@gmail.com",
		   first_name: "Jihye",
		   last_name: "Ku"
		}
	     },
             products: {
		1: { 
		   id: 1, 
		   category: ‘skin’,
		   sub_category: ‘hydrate’,
		   skin_concern: ‘mature’
		},
		2: { 
		   id: 2,
		   name: ‘classic conditioner’,
		   category: ‘hair’,
		   sub_category: ‘condition’,
		   hair_type: ‘normal’,
		   scalp_type: ‘normal’
		},
		3: { 
		   id: 3,
		   category: ‘fragrance’,
		   sub_category: ‘tacit’
		}
	     },
             cartItems: {
		1: { 
		   id: 1,
		   user_id: 1,
		   product_id: 1,
		   quantity: 2,
 		},
		2: { 
		   id: 2,
		   user_id: 2,
		   product_id: 1,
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