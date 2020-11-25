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

## Testing

The project uses a variety of testing strategies for the different frameworks.

### Airavata
- The Airavata server API system makes use of unit tests in a number of portions of the code which are run during Maven builds as well as run using Travis CI on the apache/airavata repository. However, testing the full stack of services to confirm usability of the workflow manager and job submissions does not employ any mock or unit testing. This is as set up by apache/airavata and is somewhat out of our control since our code will be pulled into their repository.
- The HTCondor extension is therefore manually tested using:
  - Docker to spin up the required backend services such as the databases and credential broker.
  - The Airavata API, job manager, and job monitor are all started in the IDE.
  - Following that, a virtual machine running Ubuntu with HTCondor and an SMTP server are installed.
    - These are then used to run a testing pool and send job notifications to our test email which the job monitor polls.
  - The PGA portal is also spun up using Docker as per the testing instructions.
    - While in the default Super Admin mode of the portal, the virtual machine compute resource is registered.
    - Disabling the Super Admin mode, the virtual machine compute resource is set up with the default gateway and set to default.
  - The Django portal is also spun up:
    - The settings are configured to all point to the local Docker services and local running Airavata API service.
    - The compute resource is registered in the settings portion of the Django portal.
    - An application is set up to run on the compute resource, such as python with support for file inputs.
  - An application is then tested using the virtual compute resource. If the application is able to complete successfully and the output on the IDE console running the Airavata services looks fine, we consider it in the working state. If anything fails, we edit code/settings/configurations to fix the issues we ran into.

### Django
- The Airavata Django Portal makes use of unit testing via Django framework, testing sub-components according to the unit tests employed. It also performs python style and syntax validation through `flake8`. This is also tested using Travis CI as it runs the Django tests, as well as yarn tests for the server.
- Travis CI also performs continuous integration on every commit and pull request, making sure code can be merged.
- The PDB parser is tested using the same Django test suite, which allows it to be tested using the same testing system.