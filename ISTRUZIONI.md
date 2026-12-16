# Menù senza database

## Prima pubblicazione
Copia nel sito, sostituendo i file con lo stesso nome: `menu.html`, `menu.json`, `qr.html`, `js/qrcode.min.js`.
`menu-widget.js` resta quello che hai già. Cancella il vecchio `js/menu.js`, se presente.

## Ogni volta che cambia il menù
1. Il locale ti manda i piatti (categoria, nome, descrizione, prezzo, allergeni, surgelati).
2. Aggiorni `menu.json` e lo pubblichi. Il QR code resta lo stesso: non si ristampa.
3. Apri il menù in finestra anonima e controlla. Aggiorna anche la copia stampata degli allergeni.

## Formato di menu.json
    [
      {"categoria":"Primi","nome":"Nome del piatto","descrizione":"Ingredienti","prezzo":12,
       "ordine":1,"allergeni":["glutine","latte","surgelato"],"disponibile":true}
    ]

`ordine` decide la posizione. Con `"disponibile": false` il piatto è nascosto.
Per i surgelati, scrivi anche "* prodotto surgelato" nella descrizione.
