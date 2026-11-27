# JapanCalc open data

Machine-readable Japanese reference data used by the calculators on [japancalc.com](https://japancalc.com/), with the official source for every figure.

日本の祝日と郵便料金のデータです。すべての数値に公的な出典を付けています。[japancalc.com](https://japancalc.com/) の計算ツールと同じデータから生成しています。

## Files

| File | Contents | Source |
|---|---|---|
| `holidays/jp-holidays.json`, `.csv` | National holidays, substitute holidays and citizens’ holidays, 2023–2029 (Japanese and English names) | [内閣府「国民の祝日」について](https://www8.cao.go.jp/chosei/shukujitsu/gaiyou.html) |
| `postage/jp-postage.json` | Letter postage (定形・定形外), express and registered-mail fees, Letterpack / Smart Letter / Click Post, size rules, JIS envelope sizes | [日本郵便](https://www.post.japanpost.jp/fee/index.html) |

## How it is checked

- **Holidays:** 2023–2027 match the Cabinet Office CSV date-for-date and name-for-name (checked 2026-11-27). 2028 and 2029 are marked `provisional: true`: the equinox days for a year are only fixed in the preceding February.
- **Postage:** checked against Japan Post’s fee pages on the dates in `meta.checked`. Envelope sizes are the JIS S 5502 table published by Japan Post.
- Corrections and check dates for the whole site: [verification log](https://japancalc.com/about/verification/).

## Updates

Holidays are updated each February when the following year’s equinox days are announced; postage when Japan Post announces a revision.

## License

This compilation is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — please credit “JapanCalc (japancalc.com)”. The underlying facts come from the Cabinet Office and Japan Post; see their sites for their own terms.
