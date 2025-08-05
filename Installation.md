# Catalog

- [Catalog](#catalog)
  - [Installation Methods](#installation-methods)
    - [Install in Visual Studio](#install-in-visual-studio)
      - [Install from nuget.org source](#install-from-nugetorg-source)
      - [Local Install](#local-install)
    - [.NET CLI](#net-cli)
    - [Package Manager Console](#package-manager-console)
  - [Recommend](#recommend)

## Installation Methods

### Install in Visual Studio

#### Install from nuget.org source

Refer to Microsoft's [document](https://learn.microsoft.com/en-us/nuget/consume-packages/install-use-packages-visual-studio#find-and-install-a-package).

1. Load a project in Solution Explorer, and then select Project > Manage NuGet Packages.
2. Select the Browse tab to display packages by popularity from the currently selected source (see Package sources). To search for a specific package, use the search box on the upper left. Select a package from the list to display its information on the right pane, which enables you to select a version to install.
3. In the right pane, select a Version from the dropdown list. If you want to include prerelease versions in the Version list, select Include prerelease.
4. To install the NuGet package, select Install. You might be asked to accept license terms or prompted to verify the installation.

#### Local Install

1. Download the `NanoRabbit.x.x.x.nupkg` at [releases page](https://github.com/velviagris/NanoRabbit/releases).
2. Open Visual Studio, setup the [Package sources](https://learn.microsoft.com/en-us/nuget/consume-packages/install-use-packages-visual-studio#package-sources), create a Package source and set `Source` as the path to .nupkg file.
3. Search NanoRabbit at Package source and install.

### .NET CLI

```shell
dotnet add package NanoRabbit --version {version}
```

See [nuget.org](https://www.nuget.org/packages/NanoRabbit) to learn more.

### Package Manager Console

```shell
Install-Package NanoRabbit
```

More details at [Microsoft Nuget Document](https://learn.microsoft.com/en-us/nuget/quickstart/install-and-use-a-package-in-visual-studio#package-manager-console)

## Recommend

- [QuickStart](https://github.com/velviagris/NanoRabbit/wiki/QuickStart)
