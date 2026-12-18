---
name: geo
description: >-
  Look up the exact country, region, city and timezone values that location and
  timezone fields, filters and flow steps take.
metadata:
  title: Geo Skill
---

# Places and timezones

Location and timezone values are codes, not free text. Look each one up before you write it, and never guess a code.

search-locations finds countries, regions and cities by name and returns their ISO country code and region code.

search-timezones finds IANA timezones by name. Pass an empty query with country codes to list every timezone those countries use.
