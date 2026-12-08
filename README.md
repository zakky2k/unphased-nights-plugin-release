# Unphased Nights Plugin Release

Unphased Nights adds **Night Planner** and **Lunar Atlas** to N.I.N.A.

## Install

Open **Plugins → Available** in N.I.N.A. and select **Unphased Nights** when listed. Install the plugin and restart N.I.N.A. The minimum supported N.I.N.A. version is shown in each release manifest.

[Browse releases](https://github.com/zakky2k/unphased-nights-plugin-release/releases) for installers, short release notes, and matching source snapshots. Beta builds are marked as prereleases.

## Source code

Download the versioned **`UnphasedNina.<version>-source.zip`** asset from the same release as your installer. It includes the source used to build the plugin, its build configuration, and the licence notices. The snapshot is released under the [Mozilla Public License 2.0](LICENSE.txt).

To build the source on Windows, install the .NET SDK specified by `global.json`, then run `dotnet build src/UnphasedNina/UnphasedNina.csproj -c Release` from the extracted source directory.
