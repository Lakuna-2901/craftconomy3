# Craftconomy3

Economy plugin for Bukkit/Paper servers, by Greatman (William Lebel).
Multi-currency accounts, bank accounts, world groups, currency exchange
and transaction logging, stored in H2 (default) or MySQL.

## Paper 1.21.1 port (3.3.1-lakuna.1)

Revived as part of the fossil-plugin revival project for Paper 1.21.1 /
Java 21. The plugin entry point is the Bukkit loader from the
prerequisite library GreatmancodeTools (same author, LGPL-3.0), revived
as Lakuna-2901/GreatmancodeTools 1.3-lakuna.1 and shaded into the jar
under `com.greatmancode.craftconomy3.tools`, exactly like the original
Gradle shadowJar relocation.

Build (Maven; the Gradle/jcenter build files are kept for reference):

    # 1. prerequisite library (not on Maven Central)
    git clone https://github.com/Lakuna-2901/GreatmancodeTools
    cd GreatmancodeTools && git checkout port/1.21.1 && mvn install
    # 2. this plugin
    mvn clean package

Port changes:

- paper-api 1.21.1 (provided), Java 21, `api-version: '1.21'`,
  Lombok 1.18.36, compiler 3.13.0, shade 3.6.2.
- HikariCP 2.4.3 -> 5.1.0 (shaded/relocated as before; slf4j-api is
  provided by the server, slf4j-simple dropped), H2 1.4.187 -> 2.2.224
  (shaded), json-simple 1.1.1 (shaded). JUnit 4.13.2 / Reflections
  0.10.2 for tests; the upstream unit tests (41) pass.
- H2 2.x: removed the deleted `MV_STORE=FALSE` setting, use
  `MODE=MySQL;NON_KEYWORDS=VALUE` (VALUE became a reserved keyword in
  H2 2.x and the config table has a `value` column; without this every
  config entry write failed with a syntax error). Note: H2 1.x database
  files are not readable by H2 2.x - export/convert an old database
  before upgrading, or start fresh.
- MySQL: Connector/J class renamed to `com.mysql.cj.jdbc.MysqlDataSource`
  (driver supplied by the server, as before) and the unsafe
  `autoDeserialize` property dropped. MySQL mode is untested in this port.
- MCStats Metrics, the BukkitDev Updater (join notice included) and
  FeatherBoard/MVdWPlaceholderAPI support removed (dead services);
  `System.CheckNewVersion` now defaults to false. The metrics helper
  methods remain as no-ops for callers.
- plugin.yml: `softdepends: [MVdWPlaceholderAPI]` corrected to
  `softdepend: [Vault]`. Note the original code never registers a Vault
  economy provider (the tools library has the abstract VaultEconomy
  class but Craftconomy3 does not instantiate it); that behaviour is
  unchanged in this port.
- First run still starts in setup mode: run `/ccsetup` in game, or set
  `System.QuickSetup.Enable: true` in config.yml before first start
  for the quick setup (Dollar currency, 100 starting balance).

## License

GNU Lesser General Public License v3 (LGPL-3.0). See `LICENSE.txt`,
`COPYING` (GPL v3) and `COPYING.LESSER` (LGPL v3); all three are shipped
inside the jar. Original copyright notices are unchanged.
