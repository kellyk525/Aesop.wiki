```js
{
	entities: {
		users: {
		1: { id: 1, },
		2: { id: 2, },
		3: { id: 3, }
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
		1: { id: 1, },
		2: { id: 2, },
		3: { id: 3, }
		},	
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