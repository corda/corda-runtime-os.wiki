# CPI

## Aim

The CPI file contains the Corda application in CPB format and the network group policy file. It is signed by the network operator. It defines a combination of application and network in the Corda 5 system.

## CPI Structure

|File                       |Description                                                           |
|---------------------------|----------------------------------------------------------------------|
|META-INF/CPI_SIG.[EC\|RSA] |JarSigner - Public key, certificate chain and signature of `.SF` file |
|META-INF/CPI_SIG.SF        |JarSigner - Filenames and hashes of files stored inside Jar           |
|META-INF/GroupPolicy.json  |Group policy added by the network operator from the MGM ([details here](https://github.com/corda/platform-eng-design/blob/27c1a9074cff41ff7bdc6136dec5c61e7db80aee/core/corda-5/corda-5.0/identity-pki/network-data-structures.md#group-properties))
|META-INF/MANIFEST.MF       |Jar manifest containing '`Corda-CPI-`' attributes                     |
|application.cpb            |CPB stored in root folder                                             |

## Manifest attributes

|Attribute         |Description                                                                 |
|------------------|----------------------------------------------------------------------------|
|Corda-CPI-Format  |CPI format version number. Assume "2.0" if missing.                         |
|Corda-CPI-Name    |CPI Name                                                                    |
|Corda-CPI-Version |CPI Version                                                                 |
|Corda-CPI-Upgrade |Allow upgrade without flow draining. If missing, will require flow draining |

## Signing

The CPI is signed by the network operator, which means sign the group policy file and the cpb file contained within the CPI. Signing the CPI can be done via `jarsigner` or via Corda cli `sign` command.

## Verification Checks

CPI's verification takes place when we upload it to Corda. CPI's verification process contains the following steps:

* CPI's signature verification.
* CPI's Manifest for required entries' existence.
* Contained CPB verification ([details here](TODO_CPB_MD_LINK)).
* Group policy file verification.

TODO: Move the following line in other CPx file CPB or CPK? 
We check the inner CPB contains all dependencies. It must be complete. We do not allow outside dependencies except the Corda platform. This check should be performed at install time to avoid running an application with missing components.

We will check the signer summary hash and version number as part of the upgrade process. The signer summary hash must match, with a higher version number to allow the upgrade.

## Installation

The CPI exists to transport software as a single file. The contents will be extracted at install time.

Once validation checks pass, then CPI's installation process takes place. Installation process includes CPI contents' extraction, parsing and storing further within the system (DB, Kafka, in memory). Once CPI gets installed, no more CPI verification checks will take place.

## Future work

These are areas for future investigation.

### White label

We want to support using a network operator name instead of the CPB name to allow network operators to run applications under their brand.

### Store CPB inside CPI

Storing the CPB inside the CPI, allows us to validate the CPB matches the one tested by QA by comparing CPB file hash.
