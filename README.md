# Atti normativi della Repubblica italiana

**Tutte le leggi dello Stato in un repository Git: ogni file è una legge, ogni commit è un cambio di legge.**

*Italian law as a Git repository: a file is a law, a commit is a change of it. [In English](#in-english)*

| Su GitHub | Qui |
|---|---|
| un file | una legge |
| un commit | una nuova versione della legge, con il giorno in cui entra in vigore |
| il diff | le parole aggiunte e quelle tolte |
| l'autore | la legge che ha deciso il cambio |

Ci sono tutti gli atti dello Stato pubblicati su [Normattiva](https://www.normattiva.it), dal 1861 a oggi, con ogni versione che
Normattiva conserva. Ogni notte il repository chiede che cosa è cambiato e aggiunge i commit che mancano.

## Da dove cominciare

Le leggi più usate hanno anche un repository tutto loro, dove ogni articolo è un file con la sua storia:
[Costituzione della Repubblica italiana](https://github.com/leggi-italiane/costituzione-della-repubblica-italiana), [Codice penale](https://github.com/leggi-italiane/codice-penale),
[Codice civile](https://github.com/leggi-italiane/codice-civile), [Nuovo codice della strada](https://github.com/leggi-italiane/nuovo-codice-della-strada),
[Codice del processo amministrativo](https://github.com/leggi-italiane/codice-del-processo-amministrativo) e
[le altre](https://github.com/orgs/leggi-italiane/repositories).

Qui ogni legge sta in `tipo/anno/numero.md`: la legge 241 del 1990 è [`legge/1990/241.md`](legge/1990/241.md).

```sh
git log --oneline -- legge/1990/241.md                       # tutte le volte che è cambiata
git log -p --word-diff -- costituzione.md                    # che cosa è cambiato, parola per parola
git log --grep "Changed-by: urn:nir:stato:legge:2017-12-27;205"  # tutto ciò che ha cambiato una legge
```

## Che cosa sapere

- **Non è il testo ufficiale.** Fa fede solo la Gazzetta Ufficiale. Questo testo viene da Normattiva (Istituto Poligrafico e Zecca dello
  Stato, CC BY 4.0) e non è un parere legale.
- **Le date.** Git non accetta date prima del 1970: per i cambi più vecchi il giorno vero è all'inizio del titolo del commit.
- **Che cosa è un cambio.** Un commit c'è quando cambia almeno una parola della legge. Le note di Normattiva, la punteggiatura e gli spazi non
  contano.
- **Chi l'ha deciso.** L'autore è la legge indicata da Normattiva. Se la fonte non la indica, il commit lo dice.
- **Le leggi abrogate** restano, con tutta la loro storia. L'ultimo commit dice «abrogata».
- **I cambi già decisi ma non ancora in vigore** entrano il giorno in cui valgono. L'elenco è nel ramo
  [`state`](../../blob/state/later.tsv).
- Mancano le leggi regionali: Normattiva non le tiene.

## Come si controlla

Ogni commit porta l'impronta del documento di Normattiva da cui viene (`Source`) e quella delle sole parole della legge (`Words`). Prima di
scrivere un commit il programma prova che nel file ci sono tutte le lettere della fonte, nello stesso ordine; se una non torna, il giro è rosso.
Una volta al mese tutto viene riletto da zero e confrontato con quello che c'è qui.

Il programma e lo standard sono in [LawReplay](https://github.com/feder-cr/lawreplay): lo stesso si può fare per ogni altro paese.

## In English

Every act of the Italian State published by Normattiva, from 1861 to today, with every version it keeps. A file is a law
(`kind/year/number.md`), a commit is a change of it, dated on the day it comes into force; its author is the law that made the change. Git holds
no date before 1970, so the real day opens the title of each commit. A commit is made only when a word of the law changes. Every night new
changes are added; once a month everything is read again from the source and compared. This is not the official text: only the Gazzetta
Ufficiale is. Source: Normattiva, Istituto Poligrafico e Zecca dello Stato, CC BY 4.0. Program and standard:
[LawReplay](https://github.com/feder-cr/lawreplay).
