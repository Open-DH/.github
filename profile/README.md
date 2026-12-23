<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Open-DH/.github/main/profile/opendh-banner.svg">
  <img alt="OpenDH. Modern software. Original hardware." src="https://raw.githubusercontent.com/Open-DH/.github/main/profile/opendh-banner-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://opendh.dev"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="https://opendh.dev/support"><b>Support the project</b></a> &nbsp;·&nbsp;
  <a href="mailto:hello@opendh.dev"><b>hello@opendh.dev</b></a>
</p>

OpenDH adds modern software to the factory 9.2-inch head unit of the Hyundai Genesis (DH) sedan.
It keeps the original screen, knob and buttons, and works beside the factory software instead of
replacing it.

> **OpenDH is in development.** The code repositories are still private, and there is nothing to
> download or install yet.

## What works today

Car results come from development builds on one car: a 2015 US Genesis with the 9.2-inch
premium head unit.

| Feature | Status | Details |
|---|---|---|
| **CarPlay** | Tested in car | Runs on the factory display through an external CarlinKit USB adapter |
| **Native apps** | Tested in car | An apps dashboard starts programs that run on the head unit itself |
| **Factory controls** | Tested in car | Home, Radio and Media move between OpenDH and the factory screens |
| **Screensavers** | Experimental | Earlier versions ran in the car. The current ones have run only in the emulator |
| **DevKit** | Emulator only | Starts the factory system on a computer, to build and test apps without a car |

Other cars, model years and regions have not been tested in a vehicle. The smaller 8-inch head
unit is a different computer and is not supported.

## The projects

| Project | What it is | License |
|---|---|---|
| **OpenDH** | The software for the head unit: the CarPlay frontend and four screensavers | MPL-2.0 |
| **DevKit** | An emulator, compiler, app kit and tests for writing your own head unit apps | Apache-2.0 |

The app kit code that becomes part of your app is Apache-2.0 or MIT, your choice. No firmware is
included: the emulator needs images that you supply.

## Taking part

Questions are welcome now at [hello@opendh.dev](mailto:hello@opendh.dev). The repositories will take
issues and pull requests once they are public. Commits need a
[DCO](https://developercertificate.org/) sign-off (`git commit -s`). There is no contributor license
agreement, and you keep the copyright in your work.

---

<sub>OpenDH is an independent project. It is not affiliated with or endorsed by Hyundai, Genesis,
Apple or CarlinKit. Their names and trademarks belong to their owners.</sub>

<sub>Created and maintained by [Adnan Oudeh](https://github.com/add99o).</sub>
