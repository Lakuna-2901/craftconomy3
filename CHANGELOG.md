# Changelog

## 3.3.1-lakuna.1 (Paper 1.21.1 port)

- Maven build: paper-api 1.21.1 / Java 21 / api-version '1.21',
  Lombok 1.18.36, shade 3.6.2. GreatmancodeTools 1.3-lakuna.1
  (prerequisite library, same author) shaded with the original
  relocation; HikariCP 5.1.0, H2 2.2.224, json-simple 1.1.1 shaded.
- H2 2.x fixes: `MV_STORE=FALSE` removed, `MODE=MySQL;NON_KEYWORDS=VALUE`
  added (VALUE reserved keyword broke config table writes).
- MySQL Connector/J class rename; `autoDeserialize` dropped.
- Metrics / Updater / FeatherBoard support removed (dead services);
  CheckNewVersion defaults to false.
- plugin.yml softdepend corrected to Vault.
- COPYING / COPYING.LESSER added; license texts shipped in the jar.
- Upstream unit tests: 41 run, all pass (H2 backend).
