# RNA Nanostructures

## Vision
This project is for RNA-Nanostructures researchers who work with the RNAMake application which provides solutions to a host of RNA 3D nanostructure challenges, the RNA-Nanostructures Science Gateway is a web-interface that provides a user-friendly experience with the RNAMake application and enables job scheduling on the Open Science Grid or Holland Computing Center. Furthermore, the RNA-Nanostructures science gateway, enables visualization of results through an easy-to-use web interface.

## Overview
RNAMake is a command-line only software suite for the design and analysis of RNA 3Dstructures. RNAMake codifies and automates decades of learned rules of 3D design, removing the requirement for painstaking manual modeling and time-consuming selection experiments that previously hampered the generation of RNA-Nanostructures. Because of its command-line only nature, it becomes difficult for other's to download the application, build it, and set it up to become usable for their needs. This project aims to remove those steps and instead get researchers modeling their RNA 3Dstructures directly from a web application without the need to understand how to set up and run the underlying program. The simulations will be done on compute resources like the Open Science Grid, which will allow for many jobs to run quickly and simultaneously. Researchers will also be given the ability to visualize the results directly from the web interface, greatly expediting the workflow.

## Documentation and Artifacts
Our project is currently setup with a [docs](https://github.com/cseseniordesign/rna-nanostructures/blob/master/docs/) folder where we keep relevant documentation and artifacts about the project such as the [roadmap](https://github.com/cseseniordesign/rna-nanostructures/blob/master/docs/roadmap.md), [definitions](https://github.com/cseseniordesign/rna-nanostructures/blob/master/docs/definitions.md), and [risk management plan](https://github.com/cseseniordesign/rna-nanostructures/blob/master/docs/risk_management.md). Documents will be added to that folder as the project progresses.

## Releases
All releases are tagged and described under [/releases](https://github.com/cseseniordesign/rna-nanostructures/releases)

## Framework
The project is being implemented with Airavata as the back-end and and a Django implementation for the front-end.

### Airavata
- The framework is functional but needs to be extended to support job submission the Open Science Grid (OSG).
    - To support job submission on the OSG, HTCondor job workflow and submission has to be supported as a job submission method in Airavata.

### Django
- The Airavata Django Portal was implemented by the Airavata developers and supports User login, application creation, and job submission using the Airavata API and system.
    - The Airavata Django Portal will be modified to incorporate the landing page design and the RNA Make application design.

## Continuous Integration

The project uses [TravisCI](https://travis-ci.com/cseseniordesign/rna-nanostructures) to perform continuous integration, allowing us to build the project on every commit and pull request. This allows us to test our code and make sure all tests are performed on any newly changed code.