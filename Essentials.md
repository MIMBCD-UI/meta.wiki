<img src="https://github.com/BreastScreening/meta/blob/master/banners/essentials_800x200.png?raw=true" width="100%" />

The [MIMBCD-UI](https://mimbcd-ui.github.io/) project is a project that deals with several modalities of medical images. Our *Framework* will incorporate information from following (see next Figure) different modalities: (i) [MammoGraphic (MG)](https://www.nibib.nih.gov/science-education/science-topics/mammography) images (both views [CC](https://radiopaedia.org/articles/craniocaudal-view?lang=us) and [MLO](https://radiopaedia.org/articles/mediolateral-oblique-view?lang=us)); (ii) [UltraSound (US)](https://www.nibib.nih.gov/science-education/science-topics/ultrasound) images; (iii) [Magnetic Resonance Imaging (MRI)](https://www.nibib.nih.gov/science-education/science-topics/magnetic-resonance-imaging-mri) volumes; and (iv) Text. If you have some questions, please follow our [FAQ](https://github.com/MIMBCD-UI/meta/wiki/FAQ) page.

<img src="https://github.com/BreastScreening/meta/blob/master/banners/mamo_800x200.png?raw=true" width="100%" />

In this page, it is intended to be used as a reference for the concepts of the project *Framework*. If you are new to our project, we recommend that you start by reviewing the concepts below and then looking at the various [prototypes](https://github.com/MIMBCD-UI/meta/wiki/Prototypes) to see how to use each.

# Index

- [Appendix](https://github.com/MIMBCD-UI/meta/wiki/Appendix)

- [Datasets](https://github.com/MIMBCD-UI/meta/wiki/Datasets)

- [Essentials](https://github.com/MIMBCD-UI/meta/wiki/Essentials)

- [FAQ](https://github.com/MIMBCD-UI/meta/wiki/FAQ)

- [Presentations](https://github.com/MIMBCD-UI/meta/wiki/Presentations)

- [Prototypes](https://github.com/MIMBCD-UI/meta/wiki/Prototypes)

- [Publications](https://github.com/MIMBCD-UI/meta/wiki/Publications)

- [Technical](https://github.com/MIMBCD-UI/meta/wiki/Technical)

- [Tools](https://github.com/MIMBCD-UI/meta/wiki/Tools)

- [User Research](https://github.com/MIMBCD-UI/meta/wiki/User-Research)

- [Video Channel](https://github.com/MIMBCD-UI/meta/wiki/Video-Channel)

# Configurations

There are a few pre-defined settings files that you can find in `config/` folders. These are [`JSON`](https://www.json.org/) files and all settings can be accessed as showed below. Our User Interface (UI) settings are also available on several folders and files.

## DICOM Server

As a DICOM server, we are using the [Orthanc](https://www.orthanc-server.com/) server. Configuring [Orthanc](https://www.orthanc-server.com/) simply consists of a configuration file. Orthanc has numerous configuration that [is documented](https://book.orthanc-server.com/users/configuration.html) in the [default configuration file](https://bitbucket.org/sjodogne/orthanc/raw/Orthanc-1.5.7/Resources/Configuration.json). Please follow the official [configuration documentation](https://book.orthanc-server.com/users/configuration.html) for more information.

## Viewer

Our [prototypes](https://github.com/MIMBCD-UI/meta/wiki/Prototypes) configuration files can be found typically on `REPOSITORY_NAME/config/` folder. Also, each [NodeJS](https://github.com/MIMBCD-UI?language=javascript) repository has a [`package.json`](https://docs.npmjs.com/files/package.json) file. This file contains a lot of meta-data about the respective repository. Mostly, it will be used for managing [dependencies](https://github.com/MIMBCD-UI/meta/wiki/Technical#dependencies) of the repository and scripts. The scripts will help in generating builds, running tests and other stuff in regards to the respective repository.

### Managing Environments

Environment files are useful when deploying on several server stages. For instance, if we want to have specific values across multiple environments (*e.g.*, `prod`, `test`, `stage` or `dev`). Our values change frequently and are highly dynamic, therefore, the environment variables can be changed easily. In our solutions, we use the `env.json` file on the `config/` folder to manage our environments.

#### Example

The following example shows us a possible `env.json` file sample:

```
{
  "environment": "sample.json"
}
```

### Environment Settings

There are several different ways to set environment variables. Each has a slightly different use case. The `dicomServer` tag configures the settings regarding the DICOM server.  The `mainserver` tag configures the settings regarding the prototype server configurations.

#### Example

The following example shows us a possible `sample.json` file sample:

```
{
  "dicomServer":
  [
    {
      "prefix": "://",
      "transferProtocol": "http",
      "hostname": "localhost",
      "portEscape": ":",
      "port": "8042",
      "suffix": "/",
      "serviceProtocol": "wadouri"
    }
  ],
  "mainServer":
  [
    {
      "prefix": "://",
      "transferProtocol": "http",
      "hostname": "localhost",
      "portEscape": ":",
      "port": "8080",
      "suffix": "/",
      "hotjar": "123456"
    }
  ]
}
```

# Quickstart

Starting with our several repositories, a User Interface (UI) is provided to use each prototype on the [client-side](https://github.com/MIMBCD-UI/meta/wiki/Essentials#client) and [server-side](https://github.com/MIMBCD-UI/meta/wiki/Essentials#server). Simply follow the `README.md` information to setup each prototype on your local machine, or in a remote server. In our prototypes, we follow a [Web Access to DICOM Objects by URI (WADO-URI)](http://dicom.nema.org/Dicom/2013/output/chtml/part18/sect_6.2.html) requests. The [WADO-URI](http://dicom.nema.org/Dicom/2013/output/chtml/part18/sect_6.2.html) requests are HTTP requests that use the GET method as defined in [IETF RFC2616](https://www.ietf.org/rfc/rfc2616.txt). A [Medium.com](https://medium.com/) story, titled as "*[Using CornerstoneJS and Orthanc to Support Deep Learning Projects](https://medium.com/oppr/using-cornerstonejs-and-orthanc-to-support-deep-learning-projects-c9675819c33a)*", introduces the ***meta tag structures*** but we still we summarize it here.

<img src="https://cdn-images-1.medium.com/max/2400/1*k6_XGp32djI2zf0yTbNoyg.png" width="100%" />

Each `.dcm` file (DICOM) contains a file header portion. We call it [File Meta Information](http://dicom.nema.org/dicom/2013/output/chtml/part10/chapter_7.html) portion working as a single [SOP Instance](https://dicom.innolitics.com/ciods/rt-plan/sop-common/00080018) (*i.e.*, a hierarchy of identifiers for each individual). For more information regarding your [SOP Instance](https://dicom.innolitics.com/ciods/rt-plan/sop-common/00080018) questions, follow [this post](https://stackoverflow.com/questions/1434918/dicom-whats-the-point-of-sopinstanceuid-tag). The header is made up of a 128-byte preamble, followed by the characters DICOM, all uppercase. The preamble must contain all zeroes if it is not used (sometimes applications will use it for proprietary data).

## Models

Usually, we use a [client-server model](https://en.wikipedia.org/wiki/Client%E2%80%93server_model) to express our [distributed structure](https://en.wikipedia.org/wiki/Distributed_computing), by partitioning tasks or workloads between the providers of a resource or service. For users accustomed to working in high-performance environments, it is natural to question whether workstations and servers have what it takes to manage medical image distribution throughout clinical institutions. For this reason, we focus on a [client-server model](https://en.wikipedia.org/wiki/Client%E2%80%93server_model) ensuring to meet or exceed the demands of today’s radiologic environments.

### Client

Our prototypes are mainly developed on web technologies such as [HTML5](https://www.w3schools.com/html/html5_intro.asp), [CSS3](https://www.w3schools.com/css/) and [JavaScript](https://www.w3schools.com/js/). Like web applications, they provide a platform-independent solution to display DICOM studies for all medical modalities. The fully customizable application is a powerful collection of [JavaScript](https://www.w3schools.com/js/) and [NodeJS](https://nodejs.org/) libraries, as well as web services, while it is perfect for any integrator who needs a fast, lightweight Medical Imaging (MI) solution (see next Figure) without sacrificing any features that health care professionals demand, including 3D volumes.

<img src="https://cdn-images-1.medium.com/max/2600/1*9wYvJPv3PB64xG0BHAACCQ.png" width="100%" />

Each prototype takes full advantage of everything modern web browsers offer, giving us a shorter learning curve and confidence that such applications will satisfy clinician's demands for User eXperience (UX) and usability. The plethora of fast access, client-side tools, and medical-specific image processing make it a premier choice for working in the health care space on a research project. The shift to a web-based system for image assessments rather than a workstation-based installed application will improve workflow efficiency. Also, it will enhance accessibility and promote collaborative image review for the radiologists at cooperating clinical institutions (see next Figure). To achieve our design goals, the viewer and all of its functionality will be delivered to client-side exclusively through the web browser.

<img src="https://sectramedical.blob.core.windows.net/uploads/2017/09/medical-image-sharing-today-vs-tomorrow-1240x620.jpg" width="100%" />

Commonly, our client-side logic will be found on the `REPOSITORY_NAME/src/client/` folder. Inside this folder, we will have the `css/` folder with all used stylesheets. Secondly, we will have the `lib/` folder where we can find the client-side used libs. Thirdly, we will have a set of basic UI components. The set of UI components are fourfold: (1) the `loaders/` folder; (2) the `modals/` folder; (3) the `tools/` folder; and (4) the `viewport/` folder. Each folder represents a specific UI behavior described as follows. The `loaders` are the set of loading methods that will show the patient's lists consumed by the [PACS](https://en.wikipedia.org/wiki/Picture_archiving_and_communication_system), *i.e.*, the [DICOM servers](https://github.com/MIMBCD-UI/meta/wiki/Essentials#dicom-server). The `modals` are just windows pop-ups that we trigger when pressing expected links. The `tools` are the buttons and respective behavior of the buttons. Finally, the `viewport` is the set of files and methods where we manage the showing images.

### Server

Our prototypes support a complete imaging metric workflow. To streamline implementation, it was tested using various DICOM servers, such as the lightweight [Orthanc server](http://www.orthanc-server.com/). By default, measurement data is stored in several JSON files database, which we call as [datasets](https://github.com/MIMBCD-UI/meta/wiki/Datasets). Researchers can configure alternate data exchange mechanisms to support their [datasets](https://github.com/MIMBCD-UI/meta/wiki/Datasets). Clinicians can leverage the prototype’s built-in [datasets](https://github.com/MIMBCD-UI/meta/wiki/Datasets) and DICOM servers to act as the central repository of DICOM images. Then any DICOM-compliant viewer or workstation can "pull" the [datasets](https://github.com/MIMBCD-UI/meta/wiki/Datasets) from the archive as needed. Accelerators may have significant constraints that limit the size of the image [datasets](https://github.com/MIMBCD-UI/meta/wiki/Datasets) they can render. Since loading images usually requires a call to a server, for the image loading we need to do it asynchronously. Our prototypes require that **Image Loaders** return an **Object** containing a **Promise** which the system will use to receive the **Image Object** asynchronously, or an **Error** if one has occurred. On the [CornerstoneJS documentation](https://docs.cornerstonejs.org/concepts/image-loaders.html), we find the same behavior workflow (see next Figure) followed by us.

<img src="https://docs.cornerstonejs.org/assets/img/image-loader-workflow.png" width="100%" />

What we do is to register the `ImageLoaders` so that we can load specific `ImageId` URL schemes. In the end, the passed back **Image Object** will resolve the **Promise** and then display it using the `displayImage()` of the [CornerstoneJS](https://docs.cornerstonejs.org/concepts/image-loaders.html) library. By default, the viewer is configured to a remote server connection. Each prototype runs the server application using [NodeJS](https://nodejs.org/) and can connect to DICOM Image Archives over both DICOM Service Exchange and DICOMWeb protocols. Nevertheless, we can find the full server-side logic on the `REPOSITORY_NAME/src/server/` folder.