# 👋🧩 Meong Patches

Patch bundle for [Morphe](https://morphe.software), built for apps I use.

## ❓ About

Meong Patches is a personal collection of Morphe patches. Each patch targets a specific app and version, and only patches that have been tested are included.

### How to use these patches

Click the button below, or manually add this repo url to Morphe Manager: https://github.com/kuchingneko28/meong

<a href="https://morphe.software/add-source?github=kuchingneko28/meong">
  <img src=".github/assets/add-to-morphe.svg" alt="Add to Morphe" height="48">
</a>

## 🩹 Patches list

<!-- PATCHES_START -->

#### A list of your patches will automatically be shown here after your first patches release is created.

<!-- PATCHES_END -->

## 🧑‍💻 Dev usage

- **Make all changes to the `dev` branch.**
- Build patches locally with `./gradlew buildAndroid`. The generated `.mpp` file is found in `patches/build/libs/patches-*.mpp` and can be applied with [Morphe-Desktop](https://github.com/MorpheApp/morphe-desktop).
- Use [semantic commit](https://www.conventionalcommits.org) messages:
  - `feat: Added a new feature`
  - `fix: Some problem now fixed`
  - `chore: Random change you do not want in the user facing changelog`
- Commits of `fix:` and `feat:` automatically generate new pre-releases from the `dev` branch. `chore:` does not create a new release.
- When `dev` is ready for a stable release, merge it into `main` (do not squash).
- Releases are handled by `release.yml`. Do not create releases or edit generated files (`patches-list.json`, `patches-bundle.json`, `PATCHES.md`, `CHANGELOG.md`) manually.

See the [Morphe patcher documentation](https://github.com/MorpheApp/morphe-patcher/blob/main/docs/1_patcher_intro.md) for guides on creating patches and fingerprints.

## 🛠️ Building locally

- Run `./gradlew buildAndroid`
- The built patches `.mpp` file is found in `patches/build/libs/patches-*.mpp`
- Patch the `.mpp` file using [Morphe-Desktop](https://github.com/MorpheApp/morphe-desktop) like any other patch bundle.

See the [Morphe documentation](https://github.com/MorpheApp/morphe-documentation) for more information.

## 📜 License

Meong Patches are licensed under the [GNU General Public License v3.0](LICENSE).

Meong Patches are not affiliated with or endorsed by the Morphe project.
