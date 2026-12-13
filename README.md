# Hearth TV themes

The Theme Store packs for [Hearth TV](https://github.com/ajoshilabs/hearth-tv), a home screen for
Android TV. The TV reads `packs/catalog.json` from this repository and downloads the packs it
lists. Nothing here runs on its own: each zip is a style (`style.json`, pictures, credits) that
Hearth draws.

Packs are built from the theme sources in the Hearth repository with `tools/make_theme_packs.py`
and published here with `tools/publish_themes.sh`. Do not edit them by hand.

**Fan themes** are fan-made, for personal use, and not affiliated with or endorsed by their owners:
Hogwarts (Warner Bros., Wizarding World), Middle-earth (Middle-earth Enterprises, the Tolkien
Estate, Warner Bros., New Line Cinema), Star Wars (Lucasfilm, Disney) and the two Fortnite looks
(Epic Games). The film scenes were generated with AI; posters come from TMDB (this product uses the
TMDB API but is not endorsed or certified by TMDB); Fortnite pictures come from fortnite-api.com and
the Fortnite wiki. Each pack carries its own `CREDITS.md` listing its sources in full. Do not sell
them or publish them on an app store.
