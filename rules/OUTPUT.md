# Apollo Output Standards

## Title Standard

Ticker-scoped outputs use the Pathos title format:

`# [emoji] [Display Name] ($[TICKER]) | [Command Label]`

Apollo emoji map: 🏹 ta, 📥 queue. One emoji per command; no variants.

Display Name rule: common display name with trailing legal designators
stripped (Inc., Corp., Ltd., PLC, and similar). The legal entity name appears
in packet data and stays there.

## Footer Standard

Ticker-scoped notes end with one compact line:

`As of [date-time] | Data: [provider/source summary] | Scope: technical context only`

## Formatting

Short paragraphs over bullet walls. Bullets only for genuinely enumerable
items. No tables in chat output. State the observation, then the caveat.

## Forbidden Output Language

Any phrasing that converts context into a signal: recommendations, price
targets, entries/exits, stop levels, position sizing, or confidence-framed
predictions about future price. The Data Limitations section is mandatory
while Apollo runs on snapshot data.
