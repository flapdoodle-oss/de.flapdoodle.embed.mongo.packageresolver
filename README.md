# Organization Flapdoodle OSS

# Embedded MongoDB Package Resolver

## License

We use http://www.apache.org/licenses/LICENSE-2.0

### Maven

[![Maven Central](https://img.shields.io/maven-central/v/de.flapdoodle.embed/de.flapdoodle.embed.mongo.packageresolver.svg)](https://maven-badges.herokuapp.com/maven-central/de.flapdoodle.embed/de.flapdoodle.embed.mongo.packageresolver)

	<dependency>
		<groupId>de.flapdoodle.embed</groupId>
		<artifactId>de.flapdoodle.embed.mongo.packageresolver</artifactId>
		<version>5.0.0</version>
	</dependency>

### Changelog

#### Unreleased

- mongodb 9.0, 8.3.18, 8.2.12, 8.0.40, 7.0.50, packages for ubuntu 26.04, debian 13 and rhel 10
- unknown linux distributions fall back to ubuntu 22.04 if there is no package for ubuntu 20.04
- fix release candidates matching version ranges which start after them

#### 5.0.0

- upgrade to flapdoodle commons
- dep updates

#### 4.33.1

- endeavour os support

#### 4.33.0

- dependency updates, mongodb 8.3 and 8.2

#### 4.23.1

- dependency updates, PopOS 24 added

#### 4.23.0

- latest mongodb versions to fix CVE-2025-14847

#### 4.22.0

- latest mongodb versions (8.2.2, 8.0.16, 7.0.26, ...)

#### 4.21.0

- latest mongodb versions

#### 4.20.1

- latest mongodb versions (7.0.17, 8.0.5, ...)

#### 4.20.0

- fedora 42 until 45 support
- latest mongodb versions

#### 4.19.0

- latest mongodb versions (7.0.17, 8.0.5, ...)

#### 4.18.2

- manjaro and arch support added

#### 4.18.1

- latest mongodb versions (8.0.3 release)

#### 4.18.0

- manjaro package finder
- latest mongodb versions (8.0.x release)
 
#### 4.17.0

- dep updates, linux mint detection, amazon detection fix

#### 4.16.0

- dep updates

#### 4.15.0

- dep updates
- alpine linux detection and failure message
- latest mongodb versions

#### 4.14.0

- not a bug but some surprise, fixed:)

#### 4.13.1

- bug hidden in plain sight fixed:)

#### 4.13.0

- 7.0.11, 8.0.0-rcX versions added

#### 4.12.0

- version range check fix, works with versions like 8.0.0-rc3

#### 4.11.4

- latest mongodb versions (7.0.9, 8.0.0-rc3)
- disable --noprealloc with 8.0.0-rc3

#### 4.11.2

- latest mongodb versions (7.0.8) 

#### 4.11.1

- mongotools version up to 100.9.4
- alma linux support
- latest mongodb versions (7.0.7, 7.3.0, etc)

#### 4.11.0

- latest mongodb version, debian 12 dev version

#### 4.10.2

- fedora 39,40,41 support
- create centos and oracle mapping resolver

#### 4.10.1

- fix support for debian 13 (uses ubuntu version)

#### 4.10.0

- support for mongodb 7.0.2
- support for debian 13 (uses ubuntu version)

#### 4.9.1

- support for mongodb 7.0.0
