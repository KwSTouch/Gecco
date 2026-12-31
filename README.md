# Gecco

[![Pod Version](http://img.shields.io/cocoapods/v/Gecco.svg?style=flat)](http://cocoadocs.org/docsets/Gecco/)
[![Pod Platform](http://img.shields.io/cocoapods/p/Gecco.svg?style=flat)](http://cocoadocs.org/docsets/Gecco/)
[![Pod License](http://img.shields.io/cocoapods/l/Gecco.svg?style=flat)](http://opensource.org/licenses/MIT)

Simply highlight items for your tutorial walkthrough, written in Swift

Gecco means Moonlight in Japanese.

![Demo](https://cloud.githubusercontent.com/assets/6880730/12470510/2d1cb602-c038-11e5-8095-a2a0d77f99db.gif)

## Usage

#### Basic

``` swift
import Gecco

class ViewController: UIViewController {
  func showSpotlight() {
    let spotlightViewController = SpotlightViewController()
    present(spotlightViewController, animated: true, completion: nil)
    spotlightViewController.spotlightView.appear(Spotlight.Oval(center: CGPointMake(x: 100, y: 100), diameter: 100))
  }
}
```

#### Custom

Please refer to [GeccoExample](https://github.com/yukiasai/Gecco/tree/master/GeccoExample).

## Installation

#### CocoaPods

```
pod 'Gecco'
```
#### Carthage

```
github "yukiasai/Gecco"
```

## Feature

- [ ] Simple notes label　on the spotlight
- [ ] Rotation
- [ ] Swift2.3

## License

Gecco is released under the MIT license. See LICENSE for details.

## Dependency security

Level: **full**: Dependabot alerts, no automatic security pull requests. Critical and high alerts are followed up as the team's dependency security agreements describe: a Fix ticket right away for a direct alert, otherwise in the two-weekly round.

Exposure: medium. Impact: medium. The library runs inside the Wait iOS app on users' devices and follows the level of the Wait repository. It has no dependencies of its own.

Decided on 2026-12-30, following SOFT-1301; security pull requests turned off on 2026-12-31 in SOFT-1623.
