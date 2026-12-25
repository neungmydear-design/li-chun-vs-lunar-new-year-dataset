# Lunar New Year vs. Li Chun (Solar Spring) Dataset (1925–2030)

An open, MIT-licensed CSV and JSON reference dataset comparing **Lunar New Year** (春节, lunar 1st month day 1) and **Li Chun** (立春, the Start of Spring solar term at 315° ecliptic longitude) for every year from **1925 to 2030** (106 years).

## Why This Dataset Exists

Most English Chinese Zodiac lookup tables only ask for a **birth year** or use **Lunar New Year** as the cutoff date. However, classical Chinese Stem-Branch (*Ganzhi* / 干支) calendars switch the Year Pillar at **Li Chun (Solar Spring)**, usually on February 3 or February 4.

Across 1925–2030 (**106 years**):
- **55 years**: Li Chun falls **before** Lunar New Year (widest gap: **16 days** in 1985 — Feb 4 vs. Feb 20).
- **49 years**: Lunar New Year falls **before** Li Chun.
- **2 years**: Both dates land on the **exact same day**.

If you were born between **January 21 and February 20**, different websites can legitimately give you two different zodiac animals depending on which cutoff they use.

## Files

- `li-chun-vs-lunar-new-year-1925-2030.csv` — Flat tabular dataset ready for Excel, Python (`pandas`), R, or SQL.
- `li-chun-vs-lunar-new-year-1925-2030.json` — Structured JSON with metadata header and array of 106 yearly entries.

## Columns

| Column | Description |
|---|---|
| `year` | Gregorian calendar year (`1925`–`2030`) |
| `lunar_new_year_date` | Lunar 1st month, day 1 (`YYYY-MM-DD`, UTC+8) |
| `li_chun_date` | Date of Li Chun solar term (`YYYY-MM-DD`, UTC+8) |
| `li_chun_time_utc8` | Exact local time of Li Chun (`HH:MM CST`, UTC+8) |
| `day_difference_lny_minus_lichun` | Positive = Li Chun came first; negative = Lunar New Year came first |
| `which_comes_first` | `Li Chun first`, `Lunar New Year first`, or `Same day` |
| `year_pillar_chinese` | Sexagenary Stem-Branch pillar starting at Li Chun (e.g. `丁未`) |
| `stem_element` | Polarity and Five Element of the year's Heavenly Stem |
| `zodiac_animal` | New zodiac animal entering that year |
| `previous_zodiac_animal` | Preceding zodiac animal before the cutoff |
| `mismatch_window_days` | Absolute number of days where the two calendars disagree |

## Interactive Checker & Related Tools

- **Interactive Li Chun vs. Lunar New Year Boundary Checker**: [elementalzodiac.com/guides/li-chun-vs-chinese-new-year](https://elementalzodiac.com/guides/li-chun-vs-chinese-new-year)
- **Free 60-Pillar Day Pillar & Birth-Date Calculator**: [elementalzodiac.com](https://elementalzodiac.com)
- **Free Two-Person Compatibility Calculator**: [elementalzodiac.com/compatibility](https://elementalzodiac.com/compatibility)

## Quick Python Example

```python
import pandas as pd

df = pd.read_csv("li-chun-vs-lunar-new-year-1925-2030.csv")
print(df[df["year"].between(2024, 2028)][[
    "year", "lunar_new_year_date", "li_chun_date", "which_comes_first", "zodiac_animal"
]])
```

## Notes & License

- Timestamps follow standard **UTC+8** (Beijing / Hong Kong Observatory convention).
- Generated with `lunar-javascript` solar-term ephemeris calculations.
- Released under the [MIT License](LICENSE).
