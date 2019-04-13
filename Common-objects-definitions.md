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
  sections:Section[]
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
  state: enum[done|not_done],
  quantity: int, 
  unit: enum[unit|gram|ml]
}
```