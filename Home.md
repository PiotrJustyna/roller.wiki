# Roller

Roller is a nice little utility that lets us generate numbers from dice expressions popular in pen and paper role playing games. Haskell implementation of [dice notation](https://en.wikipedia.org/wiki/Dice_notation).

## Usage & sample dice rolls:

### Single Terms:

#### Constant Term:
  
```bash
$ roller "4"
4
```

#### Dice Term:

```bash
$ roller "4d5"
10
```

### Combined Terms:

#### Addition:
  
```bash
$ roller "3d10 + 2"
23
```
  
#### Subtraction (verbose mode):
  
```bash
$ roller -v "3d10 - 2"
[[],[7,3,8],[-2]]
```

#### Multiple rolls:
  
```bash
$ roller -n5 "1d4"
1
3
3
2
3
```

## Build

### Code

#### Windows

```ghc -package-db=.cabal-sandbox\x86_64-windows-ghc-7.8.3-packages.conf.d Roller.hs -o bin\roller.exe```

#### Linux

```ghc -package-db=.cabal-sandbox/x86_64-linux-ghc-7.8.3-packages.conf.d Roller.hs -o bin/roller```

### Tests

#### Windows

```ghc -package-db=.cabal-sandbox\x86_64-windows-ghc-7.8.3-packages.conf.d Tests\TypesTests.hs -o bin\typestests.exe```

#### Linux

```ghc -package-db=.cabal-sandbox/x86_64-linux-ghc-7.8.3-packages.conf.d Tests/TypesTests.hs -o bin/typestests```

## Current development

Any changes made in the project are originating from the ```develop``` branch. My current focus is:

* constant refactoring - this helps me get familiar with the language
* testing/verifying the code - added some test coverage for the ```Show``` type class, but more tests needed
* adding tests to the CI process
* whatever else I think could be useful :smiley: 