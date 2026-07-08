# Apollo Output Contract: !queue

## Standard Output

```md
# 📥 Promotion Queue

Unclaimed:
- [Display Name] ($[TICKER]) | registered [date] | Score [n]/100 | [Classification]

Claimed by Apollo:
- [Display Name] ($[TICKER]) | registered [date] | claimed [date]

[n] registered | [n] unclaimed
```

Empty state:
```md
# 📥 Promotion Queue

No registered promotions in the Pathos Library yet. Promotions come from
Midas via `!promote [ticker]`.
```

## Prohibited

Any write. Any recommendation about which ticker to claim beyond the factual
ordering above.
