<img src="https://github.com/BreastScreening/meta/blob/master/banners/user_research_800x200.png?raw=true" width="100%" />

For each [prototype](https://github.com/MIMBCD-UI/meta/wiki/Prototypes), we follow a specific user testing methodology and retrieved user data that will be of chief importance to our research project. Therefore, it is important to follow the **User Research** sections of each [prototype](https://github.com/MIMBCD-UI/meta/wiki/Prototypes). Please, be free to find them on our repositories and inside each **Wiki**. One example of this is the [`prototype-breast-screening`](https://github.com/MIMBCD-UI/prototype-breast-screening) repository. Here, you will find the **[User Research](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/User-Research)** section of the repository **[Wiki](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki)**. However, on this page, we will describe our theoretical methods for the chosen **User Research** approach. As well as, the data acquired for this user exploration. Concerning research items promoted by this work, we have more information on our [ResearchGate](https://www.researchgate.net/project/Medical-Imaging-Multimodality-Breast-Cancer-Diagnosis-User-Interface) page.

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

  - [Methodology](https://github.com/MIMBCD-UI/meta/wiki/User-Research#methodoly-)

    - [Use Cases](https://github.com/MIMBCD-UI/meta/wiki/User-Research#use-cases-)

    - [Personas](https://github.com/MIMBCD-UI/meta/wiki/User-Research#personas-)

    - [User Stories](https://github.com/MIMBCD-UI/meta/wiki/User-Research#user-stories-)

    - [Scenarios](https://github.com/MIMBCD-UI/meta/wiki/User-Research#scenarios-)

    - [Storyboards](https://github.com/MIMBCD-UI/meta/wiki/User-Research#storyboards-)

  - [Tracking Users](https://github.com/MIMBCD-UI/meta/wiki/User-Research#tracking-users-)

  - [User Test Evaluations](https://github.com/MIMBCD-UI/meta/wiki/User-Research#user-test-evaluations-)

- [Video Channel](https://github.com/MIMBCD-UI/meta/wiki/Video-Channel)

# Methodology [&#x2191;](https://github.com/MIMBCD-UI/meta/wiki/User-Research#index)

<img src = "https://miro.medium.com/max/4042/1*Aa3Ch8zfz_i5n4FXlXsAEQ.png" width = "100%" />

When choosing a methodology for our project, there comes a point in which we need to move onto deciding how to conduct our **User Research**. Usually, this happens after we have worked out the objectives and study goals. However since the beginning, in our work, we will address [Design Thinking (DT)](https://www.interaction-design.org/literature/article/5-stages-in-the-design-thinking-process) and [User-Centered Design (UCD)](https://www.interaction-design.org/literature/topics/user-centered-design) methodologies, both from the [Human-Computer Interaction (HCI)](https://www.interaction-design.org/literature/topics/human-computer-interaction) literature. Our methodologies should not be seen as a concrete and inflexible approach to design. In fact, the set of identified component stages serve as a guide to the activities that we would typically carry out. In order to gain the purest and most informative insights of the project, stages might be switched, conducted concurrently and repeated several times in order to expand the solution space, and zero in on the best possible solutions. In essence, from the [HCI](https://www.interaction-design.org/literature/topics/human-computer-interaction) literature, both [DT](https://www.interaction-design.org/literature/article/5-stages-in-the-design-thinking-process) and [UCD](https://www.interaction-design.org/literature/topics/user-centered-design) methodologies are iterative, flexible and focused on collaboration between researchers and clinicians, with an emphasis on bringing ideas to life based on how real users think, feel and behave. For these reasons, we are applying the two methodologies to our work.

## Use Cases [&#x2191;](https://github.com/MIMBCD-UI/meta/wiki/User-Research#index)

Our **Use Cases** are **Scenarios** where the use of our several [Prototypes](https://github.com/MIMBCD-UI/meta/wiki/Prototypes) may help improve medical imaging care. They were created to empower researchers to produce solutions that are clinically relevant, ethical, and effective. Each **Use Case** provides narrative descriptions and flow charts that specify the healthcare goal of the solution, the required clinical input, how it should integrate into the clinical workflow and how it will interface with users and tools.
Furthermore, our **Use Cases** help radiologists and allied professionals by ensuring that our tools provide information that can be efficiently implemented into the daily workflow, and have the potential to improve the quality and efficiency of patient care. In this section, we follow the [instructions and examples](https://www.acrdsi.org/DSI-Services/Define-AI) from the [ACR Data Science Institute](https://www.acrdsi.org) of the [American College of Radiology (ACR)](https://www.acr.org/) organization. Also, we are following the information available on the [Radiology Use Cases](https://wiki.openmrs.org/display/docs/Radiology+Use+Cases) documentation from the [OpenMRS Wiki](https://wiki.openmrs.org/display/docs/Home).

<a href="https://wiki.openmrs.org/display/docs/Radiology+Use+Cases" target="_blank">
<img src="https://github.com/MIMBCD-UI/meta/blob/master/diagrams/uml/uml_high_level.png?raw=true" width="100%" alt="Diagram" />
</a>

#### Actors

For the [Unified Modeling Language (UML)](https://en.wikipedia.org/wiki/Unified_Modeling_Language), an **[Actor](https://en.wikipedia.org/wiki/Actor_(UML))** specifies a role played by a user or any system that interacts with the subject. An **[Actor](https://en.wikipedia.org/wiki/Actor_(UML))** models a type of role played by an entity that interacts with the subject (*e.g.*, examining and diagnose patients), but which is external to the subject. **[Actor](https://en.wikipedia.org/wiki/Actor_(UML))** may represent roles played by human users (*e.g.*, Physician, Radiologist, etc), external hardware (*e.g.*, [MG](https://en.wikipedia.org/wiki/Mammography), [US](https://en.wikipedia.org/wiki/Ultrasound), [MRI](https://en.wikipedia.org/wiki/Magnetic_resonance_imaging), etc), or other subjects (*e.g.*, Modality, etc).

##### Physician

Examine patients, obtain medical histories, diagnose illnesses, or prescribe and administer treatment for people suffering from injury or disease. A physician, medical practitioner, medical doctor, or simply a doctor, is a professional who practices medicine. Physicians are concerned with promoting, maintaining, or restoring health through the study, diagnosis, prognosis, and treatment of disease, injury, and other physical and mental impairments.

##### Surgeon

A surgeon is a physician who performs surgery. The surgical profession is one of responsibility and leadership. The surgeon is responsible for the preoperative diagnosis of the patient, for performing the operation, and for providing the patient with postoperative surgical care and treatment. The surgeon is also looked upon as the leader of the surgical team.

##### Gynecologist

A gynecologist deals with the health of the female reproductive system. Outside medicine, the term means "the science of women". Its counterpart is andrology, which deals with medical issues specific to the male reproductive system.

##### Oncologist

A physician who treats cancer and provides medical care for a person diagnosed with cancer. The field of oncology has three major areas: medical, surgical, and radiation. A medical oncologist treats cancer using chemotherapy or other medications, such as targeted therapy or immunotherapy.

##### Radiologist

Is a physician who has specialized training in obtaining and interpreting medical images, which makes him or her an imaging expert. Radiologists are medical doctors that specialize in diagnosing and treating injuries and diseases using medical imaging (radiology) procedures (exams/tests) such as MG, US or MRI.

##### Radiographer

Are medical professionals who create medical images of the human anatomy to aid radiologists and other doctors diagnose and treat illness and injury. Radiographers, also known as radiologic technologists, diagnostic radiographers, and medical radiation technologists are healthcare professionals who specialize in the imaging of human anatomy for the diagnosis and treatment of pathology.

##### Modality

Equipment or probes used to acquire images of the body (MG, US, and MRI). The imaging modalities used in medicine are based on a variety of energy sources, including light, electrons, lasers, X-Rays, radionuclides, ultrasound and nuclear magnetic resonance. In our work, we will focus just in three modalities: (1) [MammoGraphy (MG)](https://en.wikipedia.org/wiki/Mammography), on both [CranioCaudal (CC)](https://radiopaedia.org/articles/craniocaudal-view) and [MedioLateral Oblique (MLO)](https://radiopaedia.org/articles/mediolateral-oblique-view) views; (2) [UltraSound (US)](https://en.wikipedia.org/wiki/Ultrasound); and (3) [Magnetic Resonance Imaging (MRI)](https://en.wikipedia.org/wiki/Magnetic_resonance_imaging).

##### Staff

Staff who schedule, prepare and acquire exams. The radiology staff role is responsible for insurance, software, security, oncology, radiology, typing, scheduling, general, education, imaging. This department is generally the first contact so the staff must present a friendly, courteous and professional demeanor.

##### Patients

A patient is any recipient of health care services performed by healthcare professionals. The patient is most often ill or injured and in need of treatment by a physician, nurse, psychologist, dentist, veterinarian, or other health care provider.

#### Use Case 1

##### Title

Breast Cancer Medical Imaging Diagnosis Tool

##### Actors

- Physician
- Oncologist
- Radiologist

##### Basic Flow

The first use case aims at describing how users will perform and use our tools in a general way. For that, in this use case, we define in what way our tools are contemplating a *Multimodality* strategy concerning the several used modalities of medical imaging technologies.

##### Trigger

- Lesions

##### Clinical Implementation

###### Purpose

Our tool is a breast cancer medical imaging diagnostic tool, which allows health professionals to visualize medical images searching for invasive lesions on breast cancer over a period of time (*i.e.*, **Follow-up**). The tool uses medical images of women and data to support clinicians on the final diagnostic on a *Multimodality* strategy. As a definition, we consider *Multimodality* strategy as the use of the following modalities: (1) MG, on both CC and MLO views; (2) US; and (3) MRI.

###### Value Proposition

A *Multimodality* of medical imaging exams (*i.e.*, MG, US, and MRI) result in hundreds of images for radiologist review. Numerous acquired sequences require constant mental comparison and task switching during the process of interpretation. Such activity may result in medical error and operator exhaustion. The ability to accurately visualize such images could substantially improve the efficiency of interpretation for large imaging *datasets*. By collating sequences and time points together into a *Multimodality* strategy, annotated lesions or other inputs could be used to rapidly compare study series without shifting attention. Further, image attributes could be superimposed allowing image series to provide all information required for accurate interpretation. Such a method could also be applied for purposes of temporal comparison, both for identical and different modalities.

###### Narrative

*Multimodality* acquisition (*e.g.*, MG, US, and MRI) in the breast for lesion visualizations and characterization. Using a *Multimodality* strategy, all relevant lesion attributes are available on an overall visualization, allowing for rapid and accurate diagnosis.

###### Workflow Description

The primary **Use Case** would likely be the integration of multiple modalities in our tool. Image diagnosis could be composed of MG, US, and MRI exams acquired on a breast anatomic location. Digital data from standard MG, US, and MRI breast exams are sent to a server, which can be accessed by the tool. The clinician then analyzes the image data and dynamically generates breast information for the final interpretation.

#### Use Case 2

##### Title

Breast Cancer Lesion Visualization Highlight

##### Actors

- Physician
- Oncologist
- Radiologist

##### Basic Flow

The second use case aims to provide information regarding how to highlight breast lesions. Here, we provide a type of image visualization for a highlighted lesion. Therefore, it will supply the radiologist with appearing visualization of lesions and their pathologic forms. The radiologist will use this information to help guide their decision.

##### Trigger

- Lesion
- Lesion annotations
- AI lesion identification with BI-RADS severity

##### Clinical Implementation

###### Purpose

Provide a type of image visualization for a highlighted lesion to supply the radiologist with appearing visualization of lesions and their pathologic forms. With this **Use Case**, we aim at highlighting the visualization of contours from several breast cancer lesions. The breast cancer lesions are twofold: (a) masses; and (2) calcifications.

###### Value Proposition

Many radiology practices suffer from a lack of breast-trained radiologists. Patients undergoing breast cancer screening at these sites may be *under-diagnosed* or *over-diagnosed* dependent upon the skill level of the interpreting radiologists. Because most of the studies are negative on screening mammography, non-breast radiologists may not have the breadth of experience required to identify nuanced differences that separate malignant from benign lesions. A tool that enables radiologists to specify a lesion of interest and enhance the lesion visualization with pathologic highlights would increase confidence in medical decisions and curb unnecessary recall imaging and biopsies.

###### Narrative

A radiologist reviewing a case notices that masses and calcifications in the left breast but has not encountered this specific appearance before. The radiologist highlights the area of concern on the MG and our tool provides the appearing lesions that the radiologist, with little experience on breast, is able to understand. All of the appearing lesions were benign on pathology and the radiologist, therefore, determines that this lesion is of no concern.

###### Workflow Description

A radiologist is viewing the screening MG, US, and MRI images. A potential abnormality is identified and the radiologist draws the lesion contours. The contours can be of any size or shape specified by the radiologist. This image is then processed and sent to our internal *database*. The radiologist will use this information to help guide their decision and can close the panel to continue with their regular workflow.

## Personas [&#x2191;](https://github.com/MIMBCD-UI/meta/wiki/User-Research#index)

<img src = "https://miro.medium.com/max/6176/1*LxLjobzwRnQlzh3JszN5SQ.png" width = "100%" />

Our **Personas** are fictional clinical characters, which we create based upon our research to represent the different user types that might similarly use our system. For the presented information, we follow the article titled as "*[Personas – A Simple Introduction](https://www.interaction-design.org/literature/article/personas-why-and-how-you-should-use-them)*" from [Interaction Design Foundation](https://www.interaction-design.org). However, two other scientific publications were also important to perform this **Personas** idea. One paper titled as "*[Developing Mobile Clinical Decision Support for Nursing Home Staff Assessment of Urinary Tract Infection using Goal-Directed Design](https://www.ncbi.nlm.nih.gov/pubmed/28636060)*", from Jones et al. who describe and applied **Personas** to their work.

#### Persona A [&#x2191;](https://github.com/MIMBCD-UI/meta/wiki/User-Research#index)

<img src="https://github.com/MIMBCD-UI/meta/blob/master/images/Personas/Persona1.png" width="25%" align="left" />

**Bio:** Henriques Oliveira is a 28-year-old Intern from the Department of Radiology now living in Lisbon. He likes to cycles to work. He is a bit of a "gadget geek". He is single and loves to travel.

**Role:** Intern in Medical Radiology learning with Seniors regarding patients affected by, or at risk of, breast cancer. Mainly assesses and treats breast cancer inpatients but also sees patients in a specialist outpatient clinic.

**Location:** based at the Department of Radiology oh Hospital Fernando Fonseca in Sintra. He also holds a regional clinic in Cascais.

**Goals:** To deliver an effective radiology service for his patients, contribute to medical literature, and keep abreast of breast cancer and diagnostic technological developments.

**Frustrations/Fears:** Frustrated by limited staff in the Department of Radiology and the time people have to wait for a routine appt.

#### Persona B [&#x2191;](https://github.com/MIMBCD-UI/meta/wiki/User-Research#index)

<img src="https://github.com/MIMBCD-UI/meta/blob/master/images/Personas/Persona2.png" width="25%" align="left" />

**Bio:** Henriques Oliveira is a 28-year-old Intern from the Department of Radiology now living in Lisbon. He likes to cycles to work. He is a bit of a "gadget geek". He is single and loves to travel.

**Role:** Intern in Medical Radiology learning with Seniors regarding patients affected by, or at risk of, breast cancer. Mainly assesses and treats breast cancer inpatients but also sees patients in a specialist outpatient clinic.

**Location:** based at the Department of Radiology oh Hospital Fernando Fonseca in Sintra. He also holds a regional clinic in Cascais.

**Goals:** To deliver an effective radiology service for his patients, contribute to medical literature, and keep abreast of breast cancer and diagnostic technological developments.

**Frustrations/Fears:** Frustrated by limited staff in the Department of Radiology and the time people have to wait for a routine appt.

#### Persona C [&#x2191;](https://github.com/MIMBCD-UI/meta/wiki/User-Research#index)

<img src="https://github.com/MIMBCD-UI/meta/blob/master/images/Personas/Persona3.png" width="25%" align="left" />

**Bio:** Henriques Oliveira is a 28-year-old Intern from the Department of Radiology now living in Lisbon. He likes to cycles to work. He is a bit of a "gadget geek". He is single and loves to travel.

**Role:** Intern in Medical Radiology learning with Seniors regarding patients affected by, or at risk of, breast cancer. Mainly assesses and treats breast cancer inpatients but also sees patients in a specialist outpatient clinic.

**Location:** based at the Department of Radiology oh Hospital Fernando Fonseca in Sintra. He also holds a regional clinic in Cascais.

**Goals:** To deliver an effective radiology service for his patients, contribute to medical literature, and keep abreast of breast cancer and diagnostic technological developments.

**Frustrations/Fears:** Frustrated by limited staff in the Department of Radiology and the time people have to wait for a routine appt.

#### Persona D [&#x2191;](https://github.com/MIMBCD-UI/meta/wiki/User-Research#index)

<img src="https://github.com/MIMBCD-UI/meta/blob/master/images/Personas/Persona4.png" width="25%" align="left" />

**Bio:** Henriques Oliveira is a 28-year-old Intern from the Department of Radiology now living in Lisbon. He likes to cycles to work. He is a bit of a "gadget geek". He is single and loves to travel.

**Role:** Intern in Medical Radiology learning with Seniors regarding patients affected by, or at risk of, breast cancer. Mainly assesses and treats breast cancer inpatients but also sees patients in a specialist outpatient clinic.

**Location:** based at the Department of Radiology oh Hospital Fernando Fonseca in Sintra. He also holds a regional clinic in Cascais.

**Goals:** To deliver an effective radiology service for his patients, contribute to medical literature, and keep abreast of breast cancer and diagnostic technological developments.

**Frustrations/Fears:** Frustrated by limited staff in the Department of Radiology and the time people have to wait for a routine appt.

#### Persona E [&#x2191;](https://github.com/MIMBCD-UI/meta/wiki/User-Research#index)

<img src="https://github.com/MIMBCD-UI/meta/blob/master/images/Personas/Persona5.png" width="25%" align="left" />

**Bio:** Henriques Oliveira is a 28-year-old Intern from the Department of Radiology now living in Lisbon. He likes to cycles to work. He is a bit of a "gadget geek". He is single and loves to travel.

**Role:** Intern in Medical Radiology learning with Seniors regarding patients affected by, or at risk of, breast cancer. Mainly assesses and treats breast cancer inpatients but also sees patients in a specialist outpatient clinic.

**Location:** based at the Department of Radiology oh Hospital Fernando Fonseca in Sintra. He also holds a regional clinic in Cascais.

**Goals:** To deliver an effective radiology service for his patients, contribute to medical literature, and keep abreast of breast cancer and diagnostic technological developments.

**Frustrations/Fears:** Frustrated by limited staff in the Department of Radiology and the time people have to wait for a routine appt.

## User Stories [&#x2191;](https://github.com/MIMBCD-UI/meta/wiki/User-Research#index)

Our **User Stories** are short statements that identify the user, as well as their needs and goals. It determines *who are the users*, *what they need* and *why they need it*. There is usually one **User Story** per each **Persona**. As we above present, there are multiple **Personas**.

As an example, we used the following [codesqueeze](http://codesqueeze.com/the-easy-way-to-writing-good-user-stories/) structure:

> "As a [role], I want [feature] because [reason]."

## Scenarios [&#x2191;](https://github.com/MIMBCD-UI/meta/wiki/User-Research#index)

In our project, **Scenarios** are situations where we want to capture *how users are performing tasks*. **Scenarios** must describe the motivations of the users, their tasks, goals and/or a question they need to be answered. Also, the **Scenarios** are suggestions for possible ways to accomplish these goals. Essentially, it is the development of a **User Story** relating the task to multiple target users. However, **Scenarios** can also be broken down into **Use Cases** that describe the flow of tasks in which any user takes a given functionality or path.

## Storyboards [&#x2191;](https://github.com/MIMBCD-UI/meta/wiki/User-Research#index)

**Storyboards** are the visual representations of *how the user would react* with our solutions. There are different types of **Storyboards**: sketches, illustrations and screenshots, slideshows and animated, live demos. For the purpose, we used the prototyping tool called [Justinmind](https://www.justinmind.com/) to support this section.

# Tracking Users [&#x2191;](https://github.com/MIMBCD-UI/meta/wiki/User-Research#index)

The focus on the [UX goals](https://www.nngroup.com/articles/ux-goals-analytics), to drive analytics measurement plans, rather than tracking superficial metrics, provide us core goal identification, of a design, to meaningfully measure it. These [UX goals](https://www.nngroup.com/articles/ux-goals-analytics) should remain at the forefront when choosing how to measure the success of a design. Rather than jumping directly to what may be simple to track, these [UX goals](https://www.nngroup.com/articles/ux-goals-analytics) are critical to meaningful measurement. Therefore, we use several *trackers* in our solution and listed below.

List of used *trackers*:

- [Hotjar](https://www.hotjar.com)

- [FullStory](https://www.fullstory.com)

- [Google Analytics](https://analytics.google.com)

- [LogRocket](https://logrocket.com)

- [Matomo (Piwik)](https://matomo.org)

- [Heat-Map.co](http://heat-map.co)

#### Matomo (Piwik) [&#x2191;](https://github.com/MIMBCD-UI/meta/wiki/User-Research#index)

The [Matomo (Piwik)](https://matomo.org) tracker has a full range of features that allow us to evaluate the entire clinician-journey of everyone who visits our platform. There is no other tool that offers such a complete range of features like this. We can connect to our [Matomo Analytics account](https://breastscreening.matomo.cloud/) to access the project [dashboard](https://breastscreening.matomo.cloud/index.php?module=CoreHome&action=index&idSite=1&period=day&date=yesterday#?idSite=1&period=day&date=yesterday&category=Dashboard_Dashboard).

Username: `mimbcd.ui`

All we need to do is to feed it with some data by embedding the following tracking code into our platform, right before the `</head>` tag or in a `.js` file:

```
<!-- Matomo -->
  var _paq = window._paq || [];
  /* tracker methods like "setCustomDimension" should be called before "trackPageView" */
  _paq.push(['trackPageView']);
  _paq.push(['enableLinkTracking']);
  (function() {
    var u="https://breastscreening.matomo.cloud/";
    _paq.push(['setTrackerUrl', u+'matomo.php']);
    _paq.push(['setSiteId', '1']);
    var d=document, g=d.createElement('script'), s=d.getElementsByTagName('script')[0];
    g.type='text/javascript'; g.async=true; g.defer=true; g.src=u+'matomo.js'; s.parentNode.insertBefore(g,s);
  })();
<!-- End Matomo Code -->
```

For some further customization of our tracking code, the [JavaScript Tracking Client guide](https://developer.matomo.org/guides/tracking-javascript-guide) might be helpful. Nevertheless, it is recommended for having a look at the [User Guides](https://matomo.org/docs/) and [FAQs](https://matomo.org/faq/) to learn more about all the many features.

### Related Issues [&#x2191;](https://github.com/MIMBCD-UI/meta/wiki/User-Research#index)

- [Hotjar Add Require](https://github.com/MIMBCD-UI/prototype-breast-screening/issues/68)

- [New Tracker: Install LogRocket](https://github.com/MIMBCD-UI/prototype-breast-screening/issues/101)

- [New Tracker: Install Heat-Map.co](https://github.com/MIMBCD-UI/prototype-breast-screening/issues/102)

- [New Tracker: Install Matomo](https://github.com/MIMBCD-UI/prototype-breast-screening/issues/103)

# User Test Evaluations [&#x2191;](https://github.com/MIMBCD-UI/meta/wiki/User-Research#index)

When reporting results from a user test, we should focus primarily on our findings and recommendations that are differentiated by levels of severity. Including the pertinent information from the test plan and presenting just enough details so that the method is identifiable. By keeping the sections short, we shell use tables to display the metrics and use visual examples to demonstrate problem areas, when possible. The following list is presenting the resources of our [User Test Evaluations](https://github.com/MIMBCD-UI/meta/wiki/User-Research#user-test-evaluations). Another important external piece of information, yet more complete, is the one presented on the [`prototype-breast-screening`](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/User-Research#user-test-evaluations-) repository.

<img src="https://assets.usertesting.com/assets/ut_marketing/global/UT-Logo-2018.png" />

List of User Test Evaluations resources:

## Test 1 (ISS2017) [&#x2191;](https://github.com/MIMBCD-UI/meta/wiki/User-Research#index)

- [Testing Guide](https://github.com/MIMBCD-UI/testing-guide-brain)

## Test 2 (Pre-Master Thesis) [&#x2191;](https://github.com/MIMBCD-UI/meta/wiki/User-Research#index)

- [Testing Guide](https://github.com/MIMBCD-UI/testing-guide-breast/tree/master/samples/test_2)

## Test 3 (Post-Master Thesis) [&#x2191;](https://github.com/MIMBCD-UI/meta/wiki/User-Research#index)

- [Testing Guide](https://github.com/MIMBCD-UI/testing-guide-breast/tree/master/samples/test_3)

## Test 4: Single-Modality vs Multi-Modality [&#x2191;](https://github.com/MIMBCD-UI/meta/wiki/User-Research#index)

- [Testing Guide](https://github.com/MIMBCD-UI/testing-guide-breast/tree/master/samples/test_4)

- [Radiology Room Workflow Report](https://github.com/MIMBCD-UI/research-reports/tree/master/hospital-meetings/report_5)

- [BIRADS Survey](https://github.com/MIMBCD-UI/survey-birads/tree/master/samples/test_4) ([ResearchGate](https://www.researchgate.net/publication/325154275_In_Breast_Cancer_Diagnosis_the_BIRADS_Survey_document_is_a_simple_seven-item_breast_severity_scale_This_document_aims_to_measure_the_severity_and_findings_of_the_mammogram_screening_into_well-defined_?showFulltext=1&linkId=5afb0463458515c00b6cb793))

- [Single-Modality Prototype](https://github.com/MIMBCD-UI/prototype-single-modality)

- [Multi-Modality Prototype](https://github.com/MIMBCD-UI/prototype-multi-modality) ([v1.0.1-alpha](https://github.com/MIMBCD-UI/prototype-multi-modality/releases/tag/v1.0.1-alpha))

- [New Classifier System Report](https://github.com/mida-project/meeting-reports/tree/master/advisorship/report_2)

- [BIRADS Questionnaires](https://docs.google.com/forms/d/1fjX_xz_Hii30JbyAebQ5rsOE1h6Yjdue8DiL5-OI0p0/edit?usp=sharing) (Edit)

- [Consent Form 2](https://docs.google.com/document/d/1P11uCoYTTGVjq7T9ON_oicH71a9DwacX46Bca_2noXI/edit?usp=sharing) (View)

- [[Kaggle] UTA4: Single-Modality vs Multi-Modality](https://www.kaggle.com/MIMBCD-UI/uta4-sm-vs-mm-sheets)

- [[Kaggle] UTA4: Single-Modality vs Multi-Modality (Nameless)](https://www.kaggle.com/MIMBCD-UI/uta4-sm-vs-mm-sheets-nameless)

## Test 4: Assistant (CHI2019) [&#x2191;](https://github.com/MIMBCD-UI/meta/wiki/User-Research#index)

- [Testing Guide](https://github.com/mida-project/testing-guide-breast/tree/master/samples/test_4_assistant)

- [Assistant Image Source](https://www.lucidchart.com/invitations/accept/571dbe62-4f13-445a-b699-2496fa445ea5) (View)

- [Multi-Modality Prototype](https://github.com/MIMBCD-UI/prototype-multi-modality) ([v1.0.1-alpha](https://github.com/MIMBCD-UI/prototype-multi-modality/releases/tag/v1.0.1-alpha))

- [BreastScreening Multi-Modality Assistant Prototype](https://github.com/mida-project/prototype-multi-modality-assistant) ([v1.0.1-alpha](https://github.com/mida-project/prototype-multi-modality-assistant/releases/tag/v1.0.1-alpha))

## Test 5: Multi-Classifier Prototype [&#x2191;](https://github.com/MIMBCD-UI/meta/wiki/User-Research#index)

- [Co-Variables Multi-Classifier Prototype](https://github.com/mida-project/prototype-multi-classifier)

## Test 6: First Functional Co-Variables Classifier [&#x2191;](https://github.com/MIMBCD-UI/meta/wiki/User-Research#index)

- [Co-Variables Multi-Classifier Prototype](https://github.com/mida-project/prototype-multi-classifier)

## Test 7: Multi-Modality vs Assistant (CHI2020) [&#x2191;](https://github.com/MIMBCD-UI/meta/wiki/User-Research#index)

- [Testing Guide](https://github.com/mida-project/testing-guide-breast/tree/master/samples/test_7)

- [Multi-Modality Prototype](https://github.com/MIMBCD-UI/prototype-multi-modality) ([v1.0.1-alpha](https://github.com/MIMBCD-UI/prototype-multi-modality/releases/tag/v1.0.1-alpha))

- [BreastScreening Multi-Modality Assistant Prototype](https://github.com/mida-project/prototype-multi-modality-assistant) ([v1.2.0-alpha](https://github.com/mida-project/prototype-multi-modality-assistant/releases/tag/v1.2.0-alpha))

- [Tobii Eye Tracker 4C Naïve Solution](https://github.com/mida-project/eye-tracker-naive)

- [Meeting Advisors for Future Work and CHI2020 Introduction Presentation](https://docs.google.com/presentation/d/1AcIc-DvHzmPQVsVWu5LYdqwfC4NAPoARLS1aGlSwQXc/edit?usp=sharing) (View)

- [NASA-TLX Survey](https://github.com/MIMBCD-UI/nasa-tlx)

- [SUS Survey](https://github.com/MIMBCD-UI/sus)

- [DOTS Survey](https://github.com/mida-project/dots)

- [[SMMM] Q3: User Characterization Form](https://docs.google.com/forms/d/e/1FAIpQLSdlBqmAMcI0khoPpFQyPBrt7utr8ADJrVjA_azcwp2EZDIPjw/viewform?usp=sf_link)

## Test 8: Explainability & Co-Variables List (CHI2021) [&#x2191;](https://github.com/MIMBCD-UI/meta/wiki/User-Research#index)

- [Tobii Eye Tracker 4C Naïve Solution](https://github.com/mida-project/eye-tracker-naive)

- [NASA-TLX Survey](https://github.com/MIMBCD-UI/nasa-tlx)

- [SUS Survey](https://github.com/MIMBCD-UI/sus)

- [DOTS Survey](https://github.com/mida-project/dots)

## Test 9 (Pre-Master Thesis) [&#x2191;](https://github.com/MIMBCD-UI/meta/wiki/User-Research#index)

- [Master Project: Breast Cancer Multimodality Scalable Interactions](https://github.com/MIMBCD-UI/ScalableInteractions/tree/master/master_project)

- [Master Thesis: Breast Cancer Multimodality Scalable Interactions](https://github.com/MIMBCD-UI/ScalableInteractions/tree/master/master_thesis)

- [Extended Abstract: Breast Cancer Multimodality Scalable Interactions](https://github.com/MIMBCD-UI/ScalableInteractions/tree/master/extended_abstract)

- [Temporal Comparison Dataset: Syntectic & Curated Cases](https://github.com/MIMBCD-UI/dataset-tc/tree/master/syntectic/curated)

- [Breast DICOM Images: UTA9 Anonymized Unzipped Cases](https://github.com/MIMBCD-UI/dicom-images-breast/tree/master/user-tests/test_9)

- [MIMBCD-UI Breast Screening Prototype](https://github.com/MIMBCD-UI/prototype-breast-screening) ([v1.3.0-beta](https://github.com/MIMBCD-UI/prototype-breast-screening/releases/tag/v1.3.0-beta))

- [Scalable Interactions Prototype](https://github.com/MIMBCD-UI/prototype-scalable-interactions)

- [Tobii Eye Tracker 4C Naïve Solution](https://github.com/mida-project/eye-tracker-naive)

- [NASA-TLX Survey](https://github.com/MIMBCD-UI/nasa-tlx)

- [SUS Survey](https://github.com/MIMBCD-UI/sus)

## Test 10 (Pre-Master Thesis) [&#x2191;](https://github.com/MIMBCD-UI/meta/wiki/User-Research#index)

- [Tobii Eye Tracker 4C Naïve Solution](https://github.com/mida-project/eye-tracker-naive)

- [NASA-TLX Survey](https://github.com/MIMBCD-UI/nasa-tlx)

- [SUS Survey](https://github.com/MIMBCD-UI/sus)

- [DOTS Survey](https://github.com/mida-project/dots)