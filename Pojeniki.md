1. Wspierane typy pojemnikow
Skrypty wspieraja pojemniki dla ponizszych typow:
monety (money)
kamienie (gems)
jedzenie (food)
wszystko pozostale (other)
2. Wspierane rodzaje pojemnikow
plecak
torba
worek
sakiewka
mieszek
sakwa
wor
szkatulka
3. Zdefiniowanie pojemnika
Rodzaj pojemnika
Do kazdego typu pojemnika definiuje sie jego rodzaj oraz inne ustawienia. Przykladowo, zalozmy ze chcialbym zdefiniowac szkatulke jako pojemnik na monety. Wtedy w pliku imie.txt ustawie:
scripts.inv["money_bag_1"] = "szkatulka"

Takie ustawienie wystarczy w zupelnosci aby korzystac z najprostszego ustawienia.
Dodatkowy opis przymiotnika pojemnika
Czasem jest potrzeba zdefiniowania dodatkowego przymiotnika opisujacego dany pojemnik ktory powinien byc uzywany. Zalozmy, ze chcemy sie odnosic do niebieskiej pojemnej szkatulki. Wtedy musimy dodac nastepujace ustawienia do pliku imie.txt
scripts.inv["desc_money_bag_1"] = "niebieska pojemna"
scripts.inv["dopelniacz_money_bag_1"] = "niebieskiej pojemnej"
scripts.inv["biernik_money_bag_1"] = "niebieska pojemna"

W desc_* podajemy tylko przymiotnik.
W dopelniacz_* oraz biernik_* dodajemy odmiany przymiotnika w dopelniaczu i bierniku.
Komendy przed i po wkladaniu i wyciaganiu
Czasami przed wlozeniem czegos do pojemnika lub wzieciem czegos chcemy wykonac jakies komendy, tak samo po wzieciu. Zalozmy, ze nasza szkatulke trzymamy w plecaku (zdefiniowanym jako other_bag_1), ktory musimy najpierw otworzyc, nastepnie wziac z niego szkatulke i otworzyc ja.
Po schowaniu/wzieciu czegos, chcemy zrobic to samo ale w druga strone, czyli schowac i zamknac. Wtedy z pomoca przychodza ustawienia pre_* oraz post_*
scripts.inv["pre_money_bag_1"] = "otworz <biernik_other_bag_1>;wez <biernik_money_bag_1> z <dopelniacz_other_bag_1>;otworz <biernik_money_bag_1>;"
scripts.inv["post_money_bag_1"] = "zamknij <biernik_money_bag_1>;wloz <biernik_money_bag_1> do <dopelniacz_other_bag_1>;zamknij <biernik_other_bag_1>"

Komendy powinny byc oddzielone srednikiem. Wszystkie makra <przypadek_idpojemnika> zostana zastapione odpowiednimi pojemnikami. Ponizej lista makr ktore sa dostepne:
<money_bag_1> - jesli nie uzywamy zadnych opisow "desc" do pojemnika, da to po prostu nazwe pojemnika
<dopelniacz_money_bag_1> - jesli nie uzywamy przymiotnikow "desc" do pojemnika, da to biernik pojemnika (np. dopelniacz od "szkatulka": szkatulki). Jesli uzywamy przymiotnikow, da to forme dopelniacza do calego pojemnika (np. dopelniacz od "niebieska pojemna szkatulka": niebieskiej pojemnej szkatulki).
<biernik_money_bag_1> - jesli nie uzywamy przymiotnikow "desc" pojemnika, da to biernik pojemnika (np. biernik od "szkatulka": szkatulka). Jesli uzywamy przymiotnikow, da to forme biernika do calego pojemnika (np. biernik od "niebieska pojemna szkatulka": niebieska pojemna szkatulke).
<desc_money_bag_1> - jesli nie uzywamy przymiotnikow "desc" pojemnika, da to pojemnik (np. "szkatulka"). Jesli uzywamy przymiotnikow, da to pelny opis pojemnika (np. "niebieska pojemna szkatulka").
4. Aliasy
/pojemniki - pokaze aktualna konfiguracje pojemnikow
/wem - bierze monety z pierwszego pojemnika na monety
/wem[id] - bierze monety z [id] pojemnika na monety
/wdp [co oddzielone przecinkiem] - wlozy "co" do pojemnika "other_bag_1". Przykladowo, /wlp miedziana monete,zlota monete.
/wdp[id] [co oddzielone przecinkiem] - wlozy "co" do pojemnika "other_bag_[id]". Przykladowo, /wlp2 miedziana monete,zlota monete wlozy monety do pojemnika "other_bag_2", jesli jest on zdefiniowany.
/wzp [co oddzielone przecinkiem] - wezmie "co" z pojemnika "other_bag_1".
/wzp[id] [co oddzielone przecinkiem] - wezmie "co" z pojemnika "other_bag_[id]".
/wlp - wlozy pocztowa paczke do pojemnika "other_bag_1".
/wlp[id] - wlozy pocztowa paczke do pojemnika "other_bag_[id]".
/wep - wezmie pocztowa paczke z pojemnika "other_bag_1".
/wep[id] - wezmie pocztowa paczke z pojemnika "other_bag_[id]".