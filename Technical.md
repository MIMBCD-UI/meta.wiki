<img src="https://github.com/BreastScreening/meta/blob/master/banners/technical_800x200.png?raw=true" width="100%" />

Among our several repositories, we provide instructions for the technical issues. In those instructions, we define a set of requirements that a product or assembly must meet or exceed. So that it can be used easily by anyone. The following set of instructions will guide us for that purpose. However, any issue encountered should be reported. For that, just open a **[New issue](https://github.com/MIMBCD-UI/meta/issues/new)** and describe the problem if it is an overall issue of the project. If it is specific to a certain repository, please open a **new issue** there, not here. For more information, just follow the [technical wiki](https://github.com/MIMBCD-UI/meta-private/edit/master/wiki/Technical.md) on the [`meta-private`](https://github.com/MIMBCD-UI/meta-private) repository. Unfortunately, you need to be a member of our team to access the restricted information.

# Index

- [Appendix](https://github.com/MIMBCD-UI/meta/wiki/Appendix)

- [Channels](https://github.com/MIMBCD-UI/meta/wiki/Channels)

- [Datasets](https://github.com/MIMBCD-UI/meta/wiki/Datasets)

- [Essentials](https://github.com/MIMBCD-UI/meta/wiki/Essentials)

- [FAQ](https://github.com/MIMBCD-UI/meta/wiki/FAQ)

- [Presentations](https://github.com/MIMBCD-UI/meta/wiki/Presentations)

- [Prototypes](https://github.com/MIMBCD-UI/meta/wiki/Prototypes)

- [Publications](https://github.com/MIMBCD-UI/meta/wiki/Publications)

- [Technical](https://github.com/MIMBCD-UI/meta/wiki/Technical)

- [Tools](https://github.com/MIMBCD-UI/meta/wiki/Tools)

- [User Research](https://github.com/MIMBCD-UI/meta/wiki/User-Research)

# Dependencies

Our entire source was tested on [Unix](https://en.wikipedia.org/wiki/Unix) systems, such as [macOS](https://en.wikipedia.org/wiki/MacOS) and [Linux](https://en.wikipedia.org/wiki/Linux). The used [Linux distributions](https://en.wikipedia.org/wiki/Linux_distribution) were both [Ubuntu](https://en.wikipedia.org/wiki/Ubuntu) and [Debian](https://en.wikipedia.org/wiki/Debian). However, we are using several tools and libraries as dependencies which are described next.

## Requirements

- The primary dependency is [NodeJS](https://nodejs.org);

- It is also important to guarantee the presence of [`npm`](https://www.npmjs.com/) in your machine;

- An important library is [CornerstoneJS](https://cornerstonejs.org/);

- To host locally, you also need a [DICOM server](https://github.com/MIMBCD-UI/meta/wiki/Essentials#dicom-server);

First of all, please see [this page](https://github.com/chafey/cornerstone/wiki/architecture) for general architecture information regarding the [`cornerstone`](https://github.com/chafey/cornerstone) library. It is also important to follow the specific details regarding the [`cornerstoneTools`](https://github.com/cornerstonejs/cornerstoneTools) dependency, as well as the respective **[Architecture](https://github.com/cornerstonejs/cornerstoneTools/wiki/Architecture)**. Also, the tools are currently being designed and can be found in [this page](https://github.com/cornerstonejs/cornerstoneTools/wiki/ToolsDesignGoalsandStatus) which captures a list of notes on the design goals and issues.

The easiest [DICOM server](https://github.com/MIMBCD-UI/meta/wiki/Essentials#dicom-server) to set up is [Orthanc](http://www.orthanc-server.com/), which can be installed on your local machine. The packages in this repository are designed to use [Web Access to DICOM Objects (WADO) Service](http://dicom.nema.org/Dicom/2011/11_18pu.pdf) requests and are therefore capable of connecting to many types of [DICOM server](https://github.com/MIMBCD-UI/meta/wiki/Essentials#dicom-server). This application has been successfully tested with [Orthanc](http://www.orthanc-server.com/).

# Deployment

[TODO] Inspiration:

https://aws.amazon.com/blogs/industries/how-to-build-a-global-scalable-low-latency-and-secure-machine-learning-medical-imaging-analysis-platform-on-aws/

https://docs.aws.amazon.com/sagemaker/latest/dg/serverless-endpoints.html

https://aws.amazon.com/sagemaker/pricing/

https://explore.skillbuilder.aws/learn

https://aws.amazon.com/sagemaker/studio-lab/

https://studiolab.sagemaker.aws/