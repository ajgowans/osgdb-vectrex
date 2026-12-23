# Obscure Systems Games DB for MiSTer - Vectrex

**Testing candidate.** Physical gameplay validation is pending.

176 distinct cartridge programs and 50 paired .art overlays for the November 2026 [official Vectrex core](https://github.com/MiSTer-devel/Vectrex_MiSTer). The new VART artwork replaces legacy .ovr; compatible overlays are installed next to their ROM with matching basenames for automatic selection. All 65 standard designs and the optional Tate variants supplied by the core are preserved in the original official overlay source archive and are already provided for manual use through the official core distribution. Mine Storm startup art is supplied as the official boot2.rom separately. All 31 score-saving CRC revisions detected by the latest core are included, and the three author-bundled releases are preserved as supplied: Vectorblade v1.13, Telengard v1.03 and Neon Hawk Demo v1.0. Three additional archived 32 KiB EEPROM title-matching revisions (Thrust Spinner Hack 2, Release and Rocks n Saucers) are included for testing. Other EEPROM-enabled versions remain unverified. Original and alternate MAME cartridges, local legacy homebrew and utilities are retained with duplicate hashes removed. MAME partial images and uncertain compatibility entries are grouped for testing.

### Installation

```ini
[ajgowans/osgdb-vectrex]
db_url = https://raw.githubusercontent.com/ajgowans/osgdb-vectrex/db/db.json.zip
```
