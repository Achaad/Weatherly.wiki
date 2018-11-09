| Ülesanne  | Etapp | Punktid |
| --------  | ----- | ------- |
| Andmete surumine (st. data push) | 4. | 4p
| Võrguühenduseta kasutatav vähemalt osa funktsionaalsust| 4. | 4p 
| CDN failide Test | 3. | 0.8p
|Kokku| Punkte| 8.8p|


#  Andmete surumine (st. data push)

Veebichat aadressil www.weatherly.me/webchat on näide andmete surumisest.


#  Võrguühenduseta kasutatav vähemalt osa funktsionaalsust

Äpp võtab esimesel lehele sisenemisel tähtsamad lehed cache-sse, ning kui hiljem ilma netita lehele tagasi tulla, siis ta võtab samad lehed cache-st. Laetavate lehtede päistest on manifest="offline.appcache".  Failis offline.appcache on mainitud cache-tavad failid.

# CDN failide Test

Head fragmenti jquery failimisel proovitakse see asendada uue scriptiga.