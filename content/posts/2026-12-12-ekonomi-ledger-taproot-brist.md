---
title: "Ledger varnar bitcoinägare – säkerhetsbrist i äldre app kan röja privata nycklar"
summary: "Plånboksföretaget Ledger uppmanar vissa användare att flytta sina bitcoin omedelbart efter att en brist i äldre versioner av bolagets bitcoinapp uppdagats. Enligt Galaxy Research finns som mest omkring 1 200 bitcoin i riskzonen."
section: ekonomi
date: 2026-12-12T18:00:00
featured: false
sources:
  - name: "Decrypt"
    url: "https://decrypt.co/384994/ledger-users-urged-to-move-taproot-bitcoin-after-researcher-flags-key-exposure-flaw"
  - name: "TheStreet via Yahoo Finance"
    url: "https://finance.yahoo.com/markets/crypto/articles/ledger-urges-bitcoin-holders-act-204236990.html"
---
Ledger, som tillverkar hårdvaruplånböcker för kryptovalutor, har bekräftat en säkerhetsbrist i äldre versioner av sin bitcoinapp. Under vissa förhållanden kan de privata nycklarna till så kallade Taproot-adresser (de som börjar med "bc1p") röjas.

Bristen gäller den som har skickat bitcoin från en sådan adress med en appversion äldre än 2.6.0, som släpptes den 12 november. Problemet hänger ihop med hur appen tog fram de engångstal som används vid signering. Eftersom gamla signaturer ligger kvar på blockkedjan räcker det inte att uppdatera appen. Ledger uppmanade därför på fredagen berörda användare att flytta pengarna samma dag, helst till en helt ny plånbok. Återställningsfraser och andra adresstyper påverkas inte, enligt bolaget.

Utvecklaren Robert Clarke slog larm i torsdags efter att ha hjälpt personer vars adresser tömts. Galaxy Research har hittat 22 adresser som tömdes mellan 1 och 10 december, med sammanlagt cirka 1,1 bitcoin. Galaxy uppskattar att omkring 52 000 adresser med ungefär 1 211 bitcoin passar riskprofilen – motsvarande runt 58 miljoner dollar enligt Decrypt – men betonar att det är en övre gräns. Bristen ligger enligt Galaxy i Ledgers app och inte i bitcoin eller Taproot som sådana.
