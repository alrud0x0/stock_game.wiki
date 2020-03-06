<img width="582" alt="스크린샷 2020-03-06 오후 5 02 44" src="https://user-images.githubusercontent.com/27203639/76064154-6de65480-5fcc-11ea-9729-6c55cef4a5c9.png">

스크립트: https://github.com/alrud0x0/stock_game/blob/master/backend/script/init_stock.sql

```
// Creating tables
Table users as U {
  id int [pk, increment]
  name varchar
  passwd varchar
  email varchar
  reward long
  token varchar
}

Table games as G {
  id int [pk, increment] // auto-increment
  date datetime
  active int
}

Table stocks as S {
  id int [pk, increment]
  code varchar
  name varchar
  price long
  lastUpdate datetime
}

Table gamedata as GD {
  id int [pk, increment]
  gameId int [ref: > G.id] // inline relationship (many-to-one)
  stockId int [ref: > S.id] // inline relationship (many-to-one)
  stockCode varchar
  stockName varchar
  start int
  current int
  vote int
  rank int
}

Table user_gamedata as UGD {
  id int [pk, increment]
  userId int [ref: > U.id] // inline relationship (many-to-one)
  gameId int [ref: > G.id] // inline relationship (many-to-one)
  gamedataId int [ref: > GD.id] // inline relationship (many-to-one)
  reason varchar
}
```