# 🌙 Moon Phases & Planet Brightness · VedAstro Ephemeris

![Two bars compare the illuminated fraction of the Moon a week apart](./docs/example.png)

Compare Moon illumination, planetary brightness, elongation, and apparent diameter.

**[Try the API builder ↗](https://vedastro.org/Swiss-Ephemeris-Moon-Phases-Planetary-Magnitudes-Free-API-Builder.html)** · [Pick a scenario](#-pick-a-scenario) · [Run an example](#-run-an-example) · [Read a result](#-read-a-result)

## How large, bright and illuminated will Venus look?

Illuminated fraction measures the share of the apparent disk in sunlight. Angular diameter measures how wide that disk appears. A sky atlas needs both to draw a planet to scale, while an observing list can use apparent magnitude to sort targets by brightness. [Swiss Ephemeris phase, diameter and apparent magnitude](https://www.astro.com/swisseph/swephprg.htm#swe_pheno_ut-and-swe_pheno-planetary-phenomena).

### Drawing Venus at two dates

Request Venus at two instants and compare the diameter with the illuminated fraction. Venus can appear larger as a thin crescent when it is closer to Earth. Use the fraction to shade the disk and magnitude for the brightness label. Smaller magnitude numbers indicate brighter objects.

For a production integration, see [API pricing and key purchase options](https://vedastro.org/Developer-API-Pricing.html).

## 🚀 Run an example

Clone this repo, then run either set of commands from its root. The examples use the official SDKs and work on the public free tier. Pick any scenario name from the list below.

**Python 3.10+** · Activate a virtual environment before installing.

```sh
python -m pip install -r requirements.txt
python run.py moon-illumination
```

**Node.js 22+**

```sh
npm ci
node run.cjs moon-illumination
```

The same scenarios also run in [Java, Go, Dart, and PHP](#-more-sdks).

## 🎯 Pick a scenario

1. **How much of the Moon’s visible face was lit?**
   Run `moon-illumination`. Multiply the illuminatedFraction by 100 for percent illumination.

2. **How did the illuminated fraction change over a week?**
   Run `compare-moon-a-week-later`. Compare illuminatedFraction with the previous Moon result.

3. **How bright and how large did Venus appear?**
   Run `venus-brightness`. Read visualMagnitude and apparentDiameterDegrees. A smaller magnitude means a brighter object.

4. **How large did Jupiter appear compared with Venus?**
   Run `jupiter-diameter`. Convert apparentDiameterDegrees to arcseconds by multiplying by 3,600.

5. **How far from the Sun did the Moon appear in the sky?**
   Run `moon-elongation`. Read elongationDegrees. This angle is distinct from the illuminated fraction.

Edit the inputs and output fields in [scenarios.json](./scenarios.json) to make a scenario your own. A trailing `Z` in a timestamp means UTC.

## 📊 Read a result

**How much of the Moon’s visible face was lit?**

Multiply the illuminatedFraction by 100 for percent illumination. Here is a shortened result from the live API. Decimals are rounded for readability.

```json
{
  "object": "Moon",
  "illuminatedFraction": 0.23008654,
  "phaseAngleDegrees": 122.67185699
}
```

<details>
<summary>See the inputs for this request</summary>

The SDK calls `EphemerisAppearance` with these inputs.

```json
{
  "time": "2000-01-01T12:00:00Z",
  "objectName": "Moon",
  "geometric": false
}
```

</details>

## 🧰 More SDKs

<details>
<summary>Java</summary>

Use JDK 21 and Git. Set `JAVA_HOME` to your JDK. On Windows, enter `.sdk-java`, run `.\mvnw.cmd -DskipTests package`, then return to the example directory for the `java` command.

```sh
git clone https://github.com/VedAstro/VedAstro.Java.git .sdk-java
git -C .sdk-java checkout --detach ecc37ecdf4f4ecfe9f05a39e83f929fea062ca5d
(cd .sdk-java && ./mvnw -DskipTests package)
java --class-path .sdk-java/target/vedastro-1.0.0.jar Run.java moon-illumination
```

</details>

<details>
<summary>Go</summary>

Use Go 1.26 or later.

```sh
go mod download
go run . moon-illumination
```

</details>

<details>
<summary>Dart</summary>

Use Dart 3 and Git.

```sh
dart pub get
dart run run.dart moon-illumination
```

</details>

<details>
<summary>PHP</summary>

Use PHP 8.1 or later with the OpenSSL extension enabled and Git.

```sh
git clone https://github.com/VedAstro/VedAstro.PHP.git .sdk-php
git -C .sdk-php checkout --detach 03a0ae047fdf0038aae6c9b1385970cabccc7ee1
php run.php moon-illumination
```

</details>

If you hit the free-tier limit while trying several examples, wait a minute and run the next one.

[Browse all Ephemeris repos from the Python index](https://github.com/VedAstro/VedAstro.Ephemeris.Python) · [Node.js index](https://github.com/VedAstro/VedAstro.Ephemeris.NodeJS) · [MIT license](./LICENSE)
