<img src="https://github.com/BreastScreening/meta/blob/master/banners/essentials_800x200.png?raw=true" width="100%" />

The [MIMBCD-UI](https://mimbcd-ui.github.io/) project is a project that deals with several modalities of medical images. Our *Framework* will incorporate information from following (see next Figure) different modalities: (i) [MammoGraphic (MG)](https://www.nibib.nih.gov/science-education/science-topics/mammography) images (both views [CC](https://radiopaedia.org/articles/craniocaudal-view?lang=us) and [MLO](https://radiopaedia.org/articles/mediolateral-oblique-view?lang=us)); (ii) [UltraSound (US)](https://www.nibib.nih.gov/science-education/science-topics/ultrasound) images; (iii) [Magnetic Resonance Imaging (MRI)](https://www.nibib.nih.gov/science-education/science-topics/magnetic-resonance-imaging-mri) volumes; and (iv) Text. If you have some questions, please follow our [FAQ](https://github.com/MIMBCD-UI/meta/wiki/FAQ) page.

<img src="https://github.com/BreastScreening/meta/blob/master/banners/mamo_800x200.png?raw=true" width="100%" />

In this page, it is intended to be used as a reference for the concepts of the project *Framework*. If you are new to our project, we recommend that you start by reviewing the concepts below and then looking at the various [prototypes](https://github.com/MIMBCD-UI/meta/wiki/Prototypes) to see how to use each.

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

# Research Ecosystem Overview

### [MIMBCD-UI](https://github.com/MIMBCD-UI) → [MIDA](https://github.com/mida-project) → [BreastScreening](https://github.com/BreastScreening) → [BreastScreening-AI](https://github.com/BreastScreeningAI)

This section describes the full ecosystem of research initiatives within our lab and collaboration network. Every Master's student, PhD researcher, collaborator, or contributor must understand how these initiatives relate to each other.

This structure helps clarify:

- **Which initiative your thesis aligns with?**

- **Where your work "fits" in the broader scientific ecosystem?**

- **Which repositories you should use and why?**

- **How internal research connects to clinical and industrial deployment?**

---

## 1. MIMBCD-UI

**The conceptual, design, and HCI-driven layer**

*Typical scope:* Master's Thesis work, interface prototyping, user-centered design, annotation tools, workflow studies. The Medical Imaging Multimodality Breast Cancer Diagnosis User Interface (MIMBCD-UI) initiative began in **2015** with the goal of designing **multimodality interfaces** for MG, US, and MRI diagnosis.

Today it serves as the **exploratory space** for:

- Interactive prototypes.

- Annotation tools.

- Visualization dashboards.

- Preliminary HCI evaluations and user studies.

- Early-stage ideas before moving into larger research.

#### Examples of work aligned with MIMBCD-UI

- UI for lesion annotations  

- Explainability dashboards  

- Interaction techniques for multimodal diagnosis  

- Early-stage student prototypes  

- Human factors and workflow analysis

**GitHub context:**

MIMBCD-UI repositories usually contain front-end, visualization, testing, and rapid prototyping code.

---

## 2. MIDA  

**The methodological and scientific backbone**

Medical Imaging Diagnosis Assistant (MIDA) supports **long-term research**, including PhD and Postdoctoral work. However, it is not limited to it.

It focuses on:

- Methodological rigor  

- Study design and experimental protocols  

- Human-AI interaction frameworks  

- Behavioral and cognitive modeling  

- Trust, adoption, ambiguity, uncertainty, and explainability

MIDA generates **validated scientific research**, which later informs BreastScreening or product-level systems.

#### Examples of work aligned with MIDA

- Intelligent agent personalization.

- Assertiveness-based interactions.

- Clinical adoption modeling (*e.g.*, UTAUT, grounded theory).

- Mid-scale to large-scale user studies (clinicians, radiographers, data managers).

- Methodological frameworks for explainability and trust.

**GitHub context:**

MIDA hosts experimental pipelines, methodological implementations, and model training components.

---

# 3. BreastScreening

**The international collaboration and multimodal AI research layer**

Initially seeded by the ARC Discovery Project (University of Adelaide + University of Queensland + IST), BreastScreening focuses on **algorithmic development** and **dataset creation** at scale.

It provides:

- Multimodal datasets (MG, US, MRI, structured metadata)  

- Model families (DBN, DRL, ConvNets)  

- Detection, segmentation, and classification frameworks  

- Tools for dataset preparation and curation  

- Cross-institutional collaboration environments

BreastScreening is **not a product**. It is the **research engine** feeding scientific publications, student work, and shared model development.

#### Examples of work aligned with BreastScreening

- Multimodal lesion detection  

- DRL for fast lesion localization  

- Multimodal fusion strategies  

- BI-RADS estimation  

- Similar case retrieval systems  

- Dataset annotation pipelines and utilities

**GitHub context:**  

https://github.com/BreastScreening  

Contains curated datasets, DICOM tools, metadata repositories, and research-ready data utilities.

---

# 4. BreastScreening-AI  

**The translational, clinical, and business layer (spinoff under SensiPerception, LDA)**

BreastScreening-AI is the **commercial translation** of MIMBCD-UI, MIDA, and BreastScreening research results. It is developed under **SensiPerception, LDA** (founded 2024).

Focus areas:

- Clinically deployable AI agents  

- CE-compliant and GDPR-ready tooling  

- Hospital pilots and integration  

- Infrastructure, governance, sustainability  

- Explainable and adaptive AI systems  

- Real-world performance monitoring  

- Error reduction and workload optimization

#### Examples of work aligned with BreastScreening-AI

- Clinical pilots in public and private hospitals  

- Integration into PACS/RIS/EHR workflows  

- Governance and regulatory frameworks  

- Economic and sustainability analysis  

- Adoption strategies and training modules  

- Data interoperability and national-scale alignment

BreastScreening-AI **implements** scientific findings from all previous initiatives into a real clinical product.

---

# 5. Summary of the Ecosystem

| Layer | Purpose | Typical Work | Examples | Audience |
|-------|---------|---------------|----------|----------|
| **MIMBCD-UI** | Conceptual HCI exploration | Prototypes, interfaces, annotation tools | UI design, explainability dashboards | Master's students, HCI researchers |
| **MIDA** | Research rigor & methodology | Studies, frameworks, experiments | Trust, ambiguity, adoption, behavioral analysis | PhD/Postdoc, scientific researchers |
| **BreastScreening** | International algorithmic collaboration | Models, datasets, pipelines | DBN/DRL models, multimodal datasets | ML teams, collaborators |
| **BreastScreening-AI** | Clinical translation & commercialization | Pilots, governance, productization | Clinical deployments, GDPR, CE-IVDR | Industry partners, hospitals, SensiPerception |

---

# 6. How Students Should Use This Ecosystem

Before starting your thesis:

1. **Identify your primary initiative**  
   
- HCI/UI → MIMBCD-UI  

- Methodology / Human-AI → MIDA  

- Multimodal ML → BreastScreening  

- Deployment / adoption / governance → BreastScreening-AI  

2. **Use the relevant GitHub repos**

Each initiative has matching codebases and documentation.

3. **Understand cross-dependencies**  

- MIMBCD-UI prototypes may consume models from BreastScreening.  

- MIDA studies may use interfaces from MIMBCD-UI.  

- BreastScreening-AI integrates the outputs of *all* initiatives.

4. **Cite the correct lineage in your thesis**  

Always reference the initiative(s) your work extends or depends on.

---

# 7. Relationship Diagram (Text-Based)

MIMBCD-UI (Exploration & HCI)

↓ provides interaction concepts

MIDA (Methodology & Study Engines)

↓ provides scientific frameworks

BreastScreening (Algorithms & Datasets)

↓ provides models & data

BreastScreening-AI (Clinical Translation)

↑ feeds back real-world constraints

---

# 8. External Links

- **MIMBCD-UI**:

https://github.com/MIMBCD-UI

- **MIDA**:

https://github.com/mida-project

- **BreastScreening GitHub**:

https://github.com/BreastScreening

- **BreastScreening-AI**:

https://github.com/BreastScreeningAI

---

# 9. Why This Matters

Understanding this ecosystem ensures:

- Students know where to position their thesis.

- Collaborators see how each part fits into the whole.

- New contributors onboard faster.

- External reviewers and hospitals understand the maturity layers.

- The entire project appears coherent, intentional, and structured.

# Git

Git is an indispensable tool within the [MIMBCD-UI](https://mimbcd-ui.github.io/) initiative, enabling researchers and developers to collaborate effectively on complex codebases. In a project where the integrity and reproducibility of medical imaging experiments are paramount, the [Git tools](https://git-scm.com/doc) allows the team to manage and track every change meticulously. Researchers can create branches to explore new ideas or test novel algorithms, ensuring that experimental changes do not disrupt the main codebase. Once validated, these changes can be seamlessly merged back, preserving a comprehensive history of the project’s evolution and maintaining the scientific rigor required in medical research.

# GitHub

For the [MIMBCD-UI](https://mimbcd-ui.github.io/) initiative, GitHub is more than just a repository hosting service—it’s a vital platform for collaboration across multiple research institutions. Given the interdisciplinary nature of the project, which spans medical imaging, computer science, and human-computer interaction, GitHub provides the necessary tools to manage version control, coordinate tasks, and document progress. Features like pull requests allow team members to review and discuss code changes before they are integrated, ensuring that all contributions meet the project’s high standards. Issue tracking and discussions facilitate transparent communication, making it easier to manage the complexities of a large-scale research project spread across different labs and countries.

## Commit Messages

Within the [MIMBCD-UI](https://mimbcd-ui.github.io/) initiative, commit messages are not just technical notes, they are a critical part of the project’s documentation. Each commit message captures the details of changes made, providing a clear narrative that explains why certain decisions were taken. In a research project where every modification can impact experimental outcomes and subsequent analysis, these messages are invaluable. They ensure that all team members can trace the rationale behind changes, which is crucial for maintaining continuity, especially when revisiting past work or when onboarding new collaborators.

### Suggested Tags

In the context of the [MIMBCD-UI](https://mimbcd-ui.github.io/) initiative, using a consistent and structured tagging system in commit messages is essential. These tags allow team members to quickly understand the purpose and scope of each commit, whether it’s adding new functionality, fixing bugs, or updating documentation. Given the project’s scale and the variety of disciplines involved, clear tags help streamline collaboration by making it easier to navigate the commit history and ensure that all contributions are aligned with the project’s goals.

1. **[NEW]**:
   - **Use for**: Introducing completely new elements, such as modules, systems, or major features.
   - **Example**: `[NEW] Implement OAuth2.0 authentication`

2. **[CREATE]**:
   - **Use for**: Initial implementation of new files, directories, or basic features.
   - **Example**: `[CREATE] Initial implementation of user authentication module`

3. **[ADD]**:
   - **Use for**: Adding new components, code, or assets to an existing structure.
   - **Example**: `[ADD] Include new icons for user interface`

4. **[FEATURE]**:
   - **Use for**: Introducing a new feature to the codebase.
   - **Example**: `[FEATURE] Add multi-language support to the application`

5. **[UPDATE]**:
   - **Use for**: Modifying existing features, improving code, or making enhancements.
   - **Example**: `[UPDATE] Refactor payment processing logic for improved efficiency`

6. **[FIX]**:
   - **Use for**: Bug fixes or any corrections to existing code.
   - **Example**: `[FIX] Resolve issue with date parsing in report generation`

7. **[REFACTOR]**:
   - **Use for**: Restructuring code without changing its functionality, typically for improving readability, maintainability, or performance.
   - **Example**: `[REFACTOR] Simplify database query logic in user service`

8. **[PERF]**:
   - **Use for**: Performance improvements or optimizations.
   - **Example**: `[PERF] Optimize image loading for faster rendering`

9. **[SECURITY]**:
   - **Use for**: Security-related changes, such as vulnerability fixes or adding security measures.
   - **Example**: `[SECURITY] Implement input sanitization to prevent SQL injection`

10. **[STYLE]**:
    - **Use for**: Non-functional changes related to code formatting.
    - **Example**: `[STYLE] Apply consistent code formatting across all files`

11. **[CONFIG]**:
    - **Use for**: Changes to configuration files, CI/CD pipelines, environment settings, or build scripts.
    - **Example**: `[CONFIG] Update Dockerfile for better caching during builds`

12. **[DOCS]**:
    - **Use for**: Documentation-related changes, such as updating the README or inline comments.
    - **Example**: `[DOCS] Add usage examples to the API documentation`

13. **[REMOVE]**:
    - **Use for**: Removing code, features, or functionality that are no longer needed.
    - **Example**: `[REMOVE] Eliminate redundant error logging in service layer`

14. **[DELETE]**:
    - **Use for**: Deleting specific files, code, or assets from the project.
    - **Example**: `[DELETE] Remove outdated config files from the project`

Using these tags ensures that everyone in the project can quickly understand the purpose and context of a commit, which is especially useful in large, complex projects like MIMBCD-UI. They help maintain clarity and organization in the commit history, making it easier for team members to track progress, identify specific changes, and collaborate effectively across different research areas. This level of organization is crucial for ensuring that the project remains cohesive and that all contributions are aligned with the initiative’s overarching goals.

---

### How to Choose Between Similar Tags?

Choosing the correct tag can sometimes be tricky, especially when tags have overlapping meanings. The choice should reflect the true nature of the changes being made to ensure clarity in the commit history.

1. **[NEW] vs. [CREATE]:**
   - **[NEW]** should be used when introducing something entirely new, like a module, system, or major feature. It’s typically for larger or more significant additions to the project.
   - **[CREATE]** is best used for initial implementations, like setting up a new file, directory, or basic feature that’s part of a larger system.

2. **[ADD] vs. [NEW]:**
   - **[ADD]** is for smaller additions to existing structures, such as adding new methods to a class, new icons to an interface, or additional documentation.
   - **[NEW]** should be used when what you’re adding represents a new major component or system within the project.

3. **[REMOVE] vs. [DELETE]:**
   - **[REMOVE]** can be used when removing functionality, code, or features that aren’t necessarily file-based. It’s often broader and can apply to any part of the codebase.
   - **[DELETE]** is specifically for removing files or assets from the project. Use this tag when the action is focused on physical deletions.

4. **[UPDATE] vs. [FEATURE]:**
   - **[UPDATE]** should be used for modifications or improvements to existing features or code.
   - **[FEATURE]** is for when you’re adding a new feature to the codebase, even if it’s an extension of an existing feature set.

5. **[FIX] vs. [UPDATE]:**
   - **[FIX]** is specifically for bug fixes or corrections to existing code.
   - **[UPDATE]** is broader and includes enhancements or changes that don’t necessarily involve fixing a bug.

Understanding the nuances between these tags helps ensure that your commit messages accurately convey the nature of the changes, which is essential for maintaining a clear and navigable commit history. In a multidisciplinary project like MIMBCD-UI, where various teams and experts contribute, this clarity prevents misunderstandings and facilitates smoother collaboration. It also aids in the peer review process, allowing others to quickly grasp the significance and impact of each change, ultimately supporting the project’s scientific integrity and progress.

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

<img src="https://sectraprodstorage01.blob.core.windows.net/medical-uploads/2017/09/medical-image-sharing-today-vs-tomorrow.jpg" width="100%" />

Commonly, our client-side logic will be found on the `REPOSITORY_NAME/src/client/` folder. Inside this folder, we will have the `css/` folder with all used stylesheets. Secondly, we will have the `lib/` folder where we can find the client-side used libs. Thirdly, we will have a set of basic UI components. The set of UI components are fourfold: (1) the `loaders/` folder; (2) the `modals/` folder; (3) the `tools/` folder; and (4) the `viewport/` folder. Each folder represents a specific UI behavior described as follows. The `loaders` are the set of loading methods that will show the patient's lists consumed by the [PACS](https://en.wikipedia.org/wiki/Picture_archiving_and_communication_system), *i.e.*, the [DICOM servers](https://github.com/MIMBCD-UI/meta/wiki/Essentials#dicom-server). The `modals` are just windows pop-ups that we trigger when pressing expected links. The `tools` are the buttons and respective behavior of the buttons. Finally, the `viewport` is the set of files and methods where we manage the showing images.

### Server

Our prototypes support a complete imaging metric workflow. To streamline implementation, it was tested using various DICOM servers, such as the lightweight [Orthanc server](http://www.orthanc-server.com/). By default, measurement data is stored in several JSON files database, which we call as [datasets](https://github.com/MIMBCD-UI/meta/wiki/Datasets). Researchers can configure alternate data exchange mechanisms to support their [datasets](https://github.com/MIMBCD-UI/meta/wiki/Datasets). Clinicians can leverage the prototype’s built-in [datasets](https://github.com/MIMBCD-UI/meta/wiki/Datasets) and DICOM servers to act as the central repository of DICOM images. Then any DICOM-compliant viewer or workstation can "pull" the [datasets](https://github.com/MIMBCD-UI/meta/wiki/Datasets) from the archive as needed. Accelerators may have significant constraints that limit the size of the image [datasets](https://github.com/MIMBCD-UI/meta/wiki/Datasets) they can render. Since loading images usually requires a call to a server, for the image loading we need to do it asynchronously. Our prototypes require that **Image Loaders** return an **Object** containing a **Promise** which the system will use to receive the **Image Object** asynchronously, or an **Error** if one has occurred. On the [CornerstoneJS documentation](https://docs.cornerstonejs.org/concepts/image-loaders.html), we find the same behavior workflow (see next Figure) followed by us.

<img src="https://docs.cornerstonejs.org/assets/img/image-loader-workflow.png" width="100%" />

What we do is to register the `ImageLoaders` so that we can load specific `ImageId` URL schemes. In the end, the passed back **Image Object** will resolve the **Promise** and then display it using the `displayImage()` of the [CornerstoneJS](https://docs.cornerstonejs.org/concepts/image-loaders.html) library. By default, the viewer is configured to a remote server connection. Each prototype runs the server application using [NodeJS](https://nodejs.org/) and can connect to DICOM Image Archives over both DICOM Service Exchange and DICOMWeb protocols. Nevertheless, we can find the full server-side logic on the `REPOSITORY_NAME/src/server/` folder.