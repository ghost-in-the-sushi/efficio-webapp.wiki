# ServerError
```
{
  status: int,
  msg: string
}
```

# Token
```
{ session_token: string }
```

# HeaderAuth
```
x-auth-token: string
```

# Auth
```
{ 
  username:string, 
  password:string
} 
```

# Store
```
{
  name:string, 
  store_id:string, 
  aisles:Aisle[]
}
```

# StoreLight
```
{
  name:string, 
  store_id:string
}
```

# Aisle
```
{
  name:string, 
  aisle_id:string, 
  sort_weight:float, 
  products:Product[]
}
```

# Product
```
{
  name: string, 
  product_id: string, 
  sort_weight: float, 
  is_done: bool,
  quantity: int, 
  unit: Unit,
}
```

# Unit
enum
* Unit = 0
* Gram = 1
* Ml = 2