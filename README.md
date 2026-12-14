# Nädala menüü 🍽️

Meie pere õhtusöökide planeerija: 60 retsepti (kõik kuni 40 min), nädalaplaan esmaspäevast pühapäevani ja poenimekiri.

- **Reede** on räpsiõhtu, **pühapäev** mõnus comfort-toit ja üks õhtu nädalas on lapse lemmik.
- Vürtsikatel roogadel on alati juures lapse variant.
- Seeni ja hallitusjuuste retseptides ei ole.

## GitHub Pagesi seadistamine

1. Loo GitHubis uus repo (nt `menyy`) ja lae üles `index.html`.
2. Ava **Settings → Pages**, vali *Branch: main* ja kaust */ (root)*, seejärel **Save**.
3. Umbes minuti pärast töötab äpp aadressil `https://<kasutajanimi>.github.io/menyy/`.

Telefonis vali brauseris „Lisa avakuvale“, siis avaneb äpp nagu tavaline rakendus.

## Kasutamine

- **Nädal:** 🔄 annab päevale uue retsepti, 📖 laseb retsepti ise valida ja 👎 peidab retsepti jäädavalt. 🔒 lukustab päeva, nii et „Uus nädal“ seda ei muuda.
- **Poenimekiri:** vali päevad, mille jaoks poodi lähed. Koostisosad liidetakse kokku ja jagatakse poe osakondade järgi. 🔍 otsib toodet Selverist või Rimist.
- **Jaga:** saadab teisele pereliikmele lingi. Lingi avamisel saab ta sama plaani oma telefonis kasutusele võtta.

Plaan salvestub iga seadme brauserisse eraldi.

## Retseptide lisamine

Retseptid on failis `index.html` loendis `RECIPES` ja igaüks neist on üks `R(...)` rida. Uue retsepti saad lisada, kui kopeerid olemasoleva rea ja muudad selle sisu. Kategooria võib olla `tava`, `laps`, `raps` või `comfort`.
