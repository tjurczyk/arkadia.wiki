Wraz z wersją 4.18 skryptów, system koordynatów używanych do lokalizacji został zmieniony. Uniezależnione zostały koordynaty pomieszczenie na mapie od koordynatów wysłanych przez Arkadię.
W związku z tym konieczna jest aktualizacja mapy lub w przypadku jeżeli nie chcemy zaktualizować mapy (mamy naniesione swoje zmiany) konieczna jest konwersja (instrukcja poniżej) lub włączanie starego sposobu ustalania lokalizacji:
```
/cset amap.legacy_locate=true
```

Należy kolejno wykonać komendy:

```
/lua lfs.mkdir(getMudletHomeDir() .. "/tmp")
/lua amap.area_verifier:convert_map()
```
Zobaczymy listę konwertowanych stref.

Jeżeli chcemy podejrzeć mapę lokacji (zwłaszcza tam gdzie są błędy) to możemy użyć komendy:
```
/lua amap.area_verifier:read_area("Baccala", true)
```
Oczywiście zamieniamy *Bacalla* na nazwę strefy, która nas interesuje.

Warto ustawić sobie szerokie okno i wysoką ilość kolumn przed zawijaniem.

Żeby "naprawić" lokacje, należy je w pierwszej kolejności dodać jeżeli ich nie ma na mapie, jeżeli są to będąc na lokacji należy użyć komendy:
```
/lua amap:set_room_hash()
```