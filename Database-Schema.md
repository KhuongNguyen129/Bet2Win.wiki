![](https://media.discordapp.net/attachments/1110721109076221993/1179476189300150343/image.png?ex=6579ebcd&is=656776cd&hm=43e7b0c277071fd9cb0e21d7dd6debcc26338bf024833c2df8b7e1f1c38bda95&=&width=1706&height=1036)


```
Table games {
  id integer [primary key]
  name String
  description String
  spread Decimal
  total Decimal
  moneyline Integer
  owner Boolean
  min_bet DECIMAL(10, 2)
  max_bet DECIMAL(10, 2)
}

Table users {
  id integer [primary key]
  first_name String
  last_name String
  password Varchar
  email String
  balance DECIMAL(10, 2)
}

Table bets {
  id Integer [primary key]
  user_id Integer
  game_id Integer
  amount Integer
  outcome Boolean
  created_at timestamp
}
```