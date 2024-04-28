We welcome contributions to the Kalliope Codebase, Please read the [Contribution](https://github.com/STARIONGROUP/Kalliope/blob/development/.github/CONTRIBUTING.md) Guidelines. These explain how to make a Pull Request and the style Guidelines.

## Tickets, Documentation and Code Review

GitHub is used as source repository, for ticketing to report [issues](https://github.com/STARIONGROUP/Kalliope/issues), to plan work in sprints and to perform Code Reviews using GitHub PR's.

## IDE

The core development team of the Kalliope makes use of **Visual Studio 2022**, the community edition can be downloaded [here](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&rel=16). We make use of [Jetbrains Resharper Ultimate](https://www.jetbrains.com/dotnet/) to make our developer lives easier.
The solution contains a .DotSettings file that contains the core developer team's preferred Resharper code styles and formats.

In order to get started with Kalliope development, [download VS2022](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&channel=Release&version=VS2022) and open the .sln file to load all the projects.

## Continuous Integration

[GitHub actions](https://github.com/STARIONGROUP/Kalliope/actions) are used to perform Continuous Integration:
  - CodeQL: semantic code analysis to find security vulnerabilities.
  - Build & Test & SonarQube: build, unit test/coverage, [SonarQube Quality analysis](https://sonarcloud.io/project/overview?id=STARIONGROUP_Kalliope)

## SonarQube Status:

[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Kalliope&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Kalliope)
[![Code Smells](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Kalliope&metric=code_smells)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Kalliope)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Kalliope&metric=coverage)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Kalliope)
[![Duplicated Lines (%)](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Kalliope&metric=duplicated_lines_density)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Kalliope)
[![Lines of Code](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Kalliope&metric=ncloc)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Kalliope)
[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Kalliope&metric=sqale_rating)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Kalliope)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Kalliope&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Kalliope)
[![Reliability Rating](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Kalliope&metric=reliability_rating)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Kalliope)
[![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Kalliope&metric=security_rating)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Kalliope)
[![Technical Debt](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Kalliope&metric=sqale_index)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Kalliope)
[![Vulnerabilities](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Kalliope&metric=vulnerabilities)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Kalliope)