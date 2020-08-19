* Wed Aug 19th 2020, 11am CEST
* attending: Kenneth Hoste, Bob Droge, Peter Stol, Davide Vanzo, Carlos Fenoy, Thomas Roblitz, ...

Topics to start discussion...
### Packages

* What is part of the comp layer and what is not, i.e. which things should (not) be included?

### Management

* How do we manage this thing? Who can modify it and how?

### Testing

* How do we test things/updates? We probably need a dev branch/repo for this as well. Can we use the CI / github actions with a daily Gentoo Prefix build that Carlos found? https://github.com/EESSI/compatibility-layer/issues/3#issuecomment-674910901 .
* Use cvmfs snapshots?

### Directory structure

* cfr. https://github.com/EESSI/filesystem-layer/issues/32

### Installation procedure

Do we just keep it as it is for now, or does someone want to look into alternatives?

### Other

* Client init script (though this also overlaps with the software layer)