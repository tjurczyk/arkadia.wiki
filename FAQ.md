## 1. Jak skonfigurować poruszanie się?

Jako punkt wyjścia, możemy zaimportować wybraną przez siebie gotową konifigurację:
https://github.com/tjurczyk/arkadia/wiki/Konfiguracja-chodzenia

## 2. Nie mogę skonfigurować poprawnie pojemników...

Poniżej przykład fragmentu konfiguracji dla założonego plecaka.

```json
  "scripts.inv.other_bag_1" : "plecak",
  "scripts.inv.money_bag_1" : "plecak",
  "scripts.inv.gems_bag_1" : "plecak",
  "scripts.inv.food_bag_1" : "plecak",
  "scripts.inv.desc_money_bag_1" : "zalozony",
  "scripts.inv.dopelniacz_money_bag_1" : "zalozonego",
  "scripts.inv.biernik_money_bag_1" : "zalozony",
  "scripts.inv.desc_other_bag_1" : "zalozony",
  "scripts.inv.dopelniacz_other_bag_1" : "zalozonego",
  "scripts.inv.biernik_other_bag_1" : "zalozony",
  "scripts.inv.desc_gems_bag_1" : "zalozony",
  "scripts.inv.dopelniacz_gems_bag_1" : "zalozonego",
  "scripts.inv.biernik_gems_bag_1" : "zalozony",
  "scripts.inv.pre_money_bag_1" : "otworz <biernik_money_bag_1>",
  "scripts.inv.post_money_bag_1" : "zamknij <biernik_money_bag_1>",
  "scripts.inv.pre_gems_bag_1" : "otworz <biernik_gems_bag_1>",
  "scripts.inv.post_gems_bag_1" : "zamknij <biernik_gems_bag_1>",
  "scripts.inv.pre_other_bag_1" : "otworz <biernik_other_bag_1>",
  "scripts.inv.post_other_bag_1" : "zamknij <biernik_other_bag_1>",
```

Ew. komendami:

```
/cset scripts.inv.other_bag_1="plecak"
/cset scripts.inv.money_bag_1="plecak"
/cset scripts.inv.gems_bag_1="plecak"
/cset scripts.inv.food_bag_1="plecak"
/cset scripts.inv.desc_money_bag_1="zalozony"
/cset scripts.inv.dopelniacz_money_bag_1="zalozonego"
/cset scripts.inv.biernik_money_bag_1="zalozony"
/cset scripts.inv.desc_other_bag_1="zalozony"
/cset scripts.inv.dopelniacz_other_bag_1="zalozonego"
/cset scripts.inv.biernik_other_bag_1="zalozony"
/cset scripts.inv.desc_gems_bag_1="zalozony"
/cset scripts.inv.dopelniacz_gems_bag_1="zalozonego"
/cset scripts.inv.biernik_gems_bag_1="zalozony"
/cset scripts.inv.pre_money_bag_1="otworz <biernik_money_bag_1>"
/cset scripts.inv.post_money_bag_1="zamknij <biernik_money_bag_1>"
/cset scripts.inv.pre_gems_bag_1="otworz <biernik_gems_bag_1>"
/cset scripts.inv.post_gems_bag_1="zamknij <biernik_gems_bag_1>"
/cset scripts.inv.pre_other_bag_1="otworz <biernik_other_bag_1>"
/cset scripts.inv.post_other_bag_1="zamknij <biernik_other_bag_1>"
```