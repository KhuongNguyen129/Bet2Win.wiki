![](https://cdn.discordapp.com/attachments/1110721109076221993/1179527482538471424/image.png?ex=657a1b92&is=6567a692&hm=78a5fe60fae2bf3a2f2db4d4c238891334eaa515b63ee631abc0f35a17233825&)

```
Table games {
  id integer [primary key]
  time datetime
  team_1 String
  team_2 String
  spread_1 Decimal
  spread_2 Decimal
  total Decimal
  money_line_1 Integer
  money_line_2 Integer
  owner Boolean
  active Boolean
  result String
  bet DECIMAL(10, 2)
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

Table teams {
  id Integer [primary key]
  name String
  logo String
  state String
}


Ref: "users"."id" < "bets"."user_id"

Ref: "games"."id" < "bets"."game_id"

Ref: "users"."id" < "games"."owner"

Ref: "teams"."id" < "games"."team_1"

Ref: "teams"."id" < "games"."team_2"
```