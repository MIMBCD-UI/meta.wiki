The [MIMBCD-UI](https://mimbcd-ui.github.io/) project is a project that deals with several modalities of medical images. Our *Framework* will incorporate information from following different modalities: (i) [MammoGraphic (MG)](https://www.nibib.nih.gov/science-education/science-topics/mammography) images (both views [CC](https://radiopaedia.org/articles/craniocaudal-view?lang=us) and [MLO](https://radiopaedia.org/articles/mediolateral-oblique-view?lang=us)); (ii) [UltraSound (US)](https://www.nibib.nih.gov/science-education/science-topics/ultrasound) images; (iii) [Magnetic Resonance Imaging (MRI)](https://www.nibib.nih.gov/science-education/science-topics/magnetic-resonance-imaging-mri) volumes; and (iv) Text. If you have some questions, please follow our [FAQ](https://github.com/MIMBCD-UI/meta/wiki/FAQ) page.

In this page, it is intended to be used as a reference for the concepts of the project *Framework*. If you are new to our project, we recommend that you start by reviewing the concepts below and then looking at the various [prototypes](https://github.com/MIMBCD-UI/meta/wiki/Prototypes) to see how to use each.

# Index

- [Appendix](https://github.com/MIMBCD-UI/meta/wiki/Appendix)

- [Datasets](https://github.com/MIMBCD-UI/meta/wiki/Datasets)

- [Essentials](https://github.com/MIMBCD-UI/meta/wiki/Essentials)

- [FAQ](https://github.com/MIMBCD-UI/meta/wiki/FAQ)

- [Presentations](https://github.com/MIMBCD-UI/meta/wiki/Presentations)

- [Prototypes](https://github.com/MIMBCD-UI/meta/wiki/Prototypes)

- [Publications](https://github.com/MIMBCD-UI/meta/wiki/Publications)

- [Tools](https://github.com/MIMBCD-UI/meta/wiki/Tools)

- [Video Channel](https://github.com/MIMBCD-UI/meta/wiki/Video-Channel)

# Configurations

There are a few pre-defined settings files that you can find in `config/` folders. These are [`JSON`](https://www.json.org/) files and all settings can be accessed as showed below. Our User Interface (UI) settings are also available on several folders and files.

## DICOM Server

As a DICOM server, we are using the [Orthanc](https://www.orthanc-server.com/) server. Configuring [Orthanc](https://www.orthanc-server.com/) simply consists of a configuration file. Orthanc has numerous configuration that [is documented](https://book.orthanc-server.com/users/configuration.html) in the [default configuration file](https://bitbucket.org/sjodogne/orthanc/raw/Orthanc-1.5.7/Resources/Configuration.json). Please follow the official [configuration documentation](https://book.orthanc-server.com/users/configuration.html) for more information.

## Viewer

Our Viewers configuration files can be found typically on `REPOSITORY_NAME/config/` folder. Also, each [NodeJS](https://github.com/MIMBCD-UI?language=javascript) repository has a [`package.json`](https://docs.npmjs.com/files/package.json) file. This file contains a lot of meta-data about the respective repository. Mostly, it will be used for managing dependencies of the repository and scripts. The scripts will help in generating builds, running tests and other stuff in regards to the respective repository.