Welcome to the gadsu wiki!

# Build commands

Run all tests:

    ./gradlew test testUi

Build a single, executable JAR:

    ./gradlew fatJar

Create a MacOS specific APP or DMG file:

    ./gradlew createApp -Dgadsu.enableMacBundle=true
    ./gradlew createDmg -Dgadsu.enableMacBundle=true



# Links

## Requirements

* [Backlog](RE_Backlog)
* [Export feature](RE_Export)

## Technical

* [XProperties](TE_XProperties)
* [Database Versions](Database Versions)

## Misc

If you need help with **MarkDown**, lookup the [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet).


Coverage
============================================================
![Coverage Graph](https://codecov.io/github/christophpickl/gadsu/branch.svg?branch=master)
<!--- ![codecov.io](`https://codecov.io/gh/christophpickl/gadsu/branch/master/graphs/icicle.svg`) -->

[Coverage Report](https://codecov.io/gh/christophpickl/gadsu/tree/76de6ea6948c9497d2eaa46a9d9eefc33a58bb87/src/main/kotlin/at/cpickl/gadsu)
