<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# hijri

**The Hijri calendar, prayer times and the Qibla**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Hijri dates for invoices, accounts and office work, written and read in Arabic and English, with the prayer times and the direction of the Kaaba for any place. Gregorian dates and time zones are those of the [datetime](https://github.com/supax0/datetime) package.

## Features

- The Umm al-Qura calendar from its published month starts, for the years 1343 to 1500 (1 August 1924 to 16 November 2077)
- The arithmetic calendar for the years 1 to 9665, with the civil or the astronomical epoch and four patterns of leap years
- Conversion to and from Gregorian dates, days since 1970 and Unix seconds, in a time zone or at an offset
- Lengths of months and years, weekdays, days, months and years added, differences and comparison
- An adjustment of up to two days, where the moon was seen on another day
- Dates as text in four styles or by a pattern, and read back, with Arabic-Indic or Latin digits and the names of Unicode CLDR
- Fajr, sunrise, Dhuhr, Asr, Maghrib and Isha, midnight and the last third of the night
- Eighteen methods of calculation, or angles of your own, with both rules for Asr and the longer Isha of Umm al-Qura in Ramadan
- Rules for high latitudes and for places where the sun does not rise or set, the height of the place, minutes added to each prayer, and rounding
- The direction of the Kaaba and the distance to it
- Error messages in Arabic and English

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add hijri
```

## Modules

`import hijri` brings in all but the last three.

| Module | Arabic name | Contents |
|---|---|---|
| `hijri.calendar` | `هجري.تقويم` | Hijri dates, conversion and arithmetic |
| `hijri.tabular` | `هجري.حسابي` | Epochs and leap years of the arithmetic calendar |
| `hijri.names` | `هجري.أسماء` | Names of months, weekdays and the era |
| `hijri.format` | `هجري.تنسيق` | Dates written as text |
| `hijri.parse` | `هجري.تحليل` | Dates read from text |
| `hijri.position` | `هجري.موقع` | A place by its latitude and longitude |
| `hijri.settings` | `هجري.إعدادات` | Methods of calculation and their settings |
| `hijri.prayer_times` | `هجري.مواقيت` | Prayer times of a day |
| `hijri.qibla` | `هجري.قبلة` | Direction and distance of the Kaaba |
| `hijri.error` | `هجري.أخطاء` | Error types |
| `hijri.umm_al_qura` | `هجري.أم_القرى` | The month table alone |
| `hijri.solar` | `هجري.شمس` | The position of the sun |
| `hijri.failure` | `هجري.فشل` | Conversion of the errors to the standard error type |

## Notes

- A date outside the calendar's years is an error. No other calendar takes its place.
- The month starts are those that were printed: the newspaper Umm al-Qura for 1343 to 1355, the comparison calendar of King Fahd University of Petroleum and Minerals for 1356 to 1411, and the official calendar after that. Eight months before 1365 have 28 or 31 days, as they were printed.
- Other software has other tables: they agree on 1420 to 1450, and can be a day or two apart in other years. The years after 1450 may still be revised by those who publish the calendar.
- A date runs from midnight to midnight. The Hijri day begins at sunset, so a program that needs the date of an evening adds a day after Maghrib.
- The arithmetic calendar can be a day or two away from the calendar of a country.
- Religious dates that depend on seeing the moon follow the authority of each country. Calendars calculated from the moon's visibility are not included.
- Prayer times are calculated. For public use, compare them with the timetable of the local authority, and correct them with the minutes of each prayer.
- Where the sun does not rise or set there is an error, unless a rule was chosen that takes the times of the nearest latitude or the nearest day. Such times say that they are substitutes.
- The Moonsighting Committee's method has its own twilight for each season and latitude in place of the rule for high latitudes.
- The longer Isha in Ramadan follows the Umm al-Qura calendar of the requested day, with its own adjustment.
- The direction of the Kaaba is measured from true north. A magnetic compass needs the declination of its place, which is not included.
- Time zone data is not included; the program gives the directory of the zone files.

## License

[MIT](../../LICENSE)
