# Disclaimer

Disclaimer: Please do not submit any confidential information to the Project Community. All presentation materials, proposals, meeting minutes and/or supporting documents are published by OCP and are open to the public in accordance to OCP's Bylaws and IP Policy. This can be found on the OCP [OCP Policies](https://www.opencompute.org/about/ocp-policies/) page. If you have any questions please contact OCP.

# Welcome

Welcome to the OCP Open Boot and Management Framework (OBMF) Workstream. 

This workstream is an "open CLA" Workstream under [OCP Hardware Management Project](https://www.opencompute.org/projects/hardware-management). The group welcomes new members and all join requests will be accepted after signing the standard OCP CLA by the joining company. If you want to join, please contact the chairs at the emails provided below.

# Charter
## **Requirements and objectives for the Specification**
A specification to prescribe the DC-SCM interface (or a list of recommended physical interfaces) and standardized protocol for use in boot, configuration and runtime communication between Host Processor or other devices on the Host Processor Module (HPM) and Baseboard Management Controller (BMC) on the DC-SCM Module. The new protocol and interface shall meet the following requirements:
* Host Processor (CPU) vendor agnostic
* Applicable to non-DC-SCM use cases
* Reusable for other devices e.g. PCIe Cards, CXL Cards, etc.
* Should be physical interface agnostic protocol (e.g., MCTP/PLDM) 
* Recommended physical interface choices for DC-SCM use cases
* Supporting adoption model for vendor specific features (vendor extensions)
* Leveraging OCP standards & DMTF standards
* Align to existing security standards and requirements (e.g., SPDM)

## **Scope**
Definition of protocol details including but not limited to use cases and applicability, definition of initiator and target, protocol states definitions and state transition flows, API definition, message formats and encoding, security requirements, alignment and reuse of existing communication standards defined by DMTF.
Definition of firmware requirements and operation for purposes of protocol initialization and usage.
Additional details and design documents to improve interoperability between vendors.
Requirements pertaining to the use of other devices and specifications including but not limited to MHS, DC-SCM, Streaming Boot, DMTF MCTP, DMTF PLDM.

## **Out of scope**
Firmware implementation, creation of any new security protocols/methodologies, electrical compliance requirements.

# Workstream Leadership
* [Janusz Jurski (Intel)](mailto:janusz.jurski@ocproject.net)
* [Bharat Pillilli (Microsoft)](mailto:bharat.pillilli@microsoft.com)

# Mailing List
Subscribe to get updates from OBMF WS and provide your feedback via public mailing list [OCP OBMF at Groups.io](https://ocp-all.groups.io/g/ocp-obmf).

# Published Documents

## Latest

| Type | Title | Revision | Date |
|:-------:|:-------:|:-------:|:-------:|
|Specification Errata|[OCP Open Boot and Management Framework - Interface Consolidation Protocol (OBMF-ICP) Specification Version 1.0.0 Errata](https://github.com/opencomputeproject/ocp-obmf/blob/main/OBMF-ICP%20Specification/obmf-icp-1-0-0_Errata1_RC1.pdf)|Errata Revision 1.0.0|December 9, 2026|
|Specification|[OCP Open Boot and Management Framework - Interface Consolidation Protocol (OBMF-ICP) Specification](https://www.opencompute.org/wp-content/uploads/2026/10/obmf-icp-1-0-0.pdf)|1.0.0|October 7, 2026|
|Supplemental|[OCP Open Boot and Management Framework - Interface Consolidation Protocol (OBMF-ICP) Specification Supplement - RDL Files](https://github.com/opencomputeproject/ocp-obmf/tree/main/RDL_Files)|0.7|October 10, 2025|
|Specification|[Universal Serial Bus Device Class Specification for OCP Open Boot and Management Framework - Interface Consolidation Protocol](https://www.opencompute.org/documents/obmf-icp-over-usb-1-0-pdf)|1.0|April 10, 2026|
|Specification|[DMTF Standard. DSP0295, OBMF-ICP over Management Component Transport Protocol (MCTP) Binding Specification](https://www.dmtf.org/sites/default/files/DSP0295_1.0.0WIP80.pdf)|0.8WIP|March 30, 2026|

## Historical

| Type | Title | Revision | Date |
|:-------:|:-------:|:-------:|:-------:|
|Requirements|[OBMF Requirements](https://docs.google.com/spreadsheets/d/1GCZxRVyMVSAH4PhWPj1_HNDjSJf8fc3pjWWKpv7WYAU/edit?usp=sharing)|0.8|June 2, 2025|
|Specification|[OCP Open Boot and Management Framework - Interface Consolidation Protocol (OBMF-ICP) Specification](https://github.com/opencomputeproject/ocp-obmf/blob/main/OBMF-ICP%20Specification/OBMF-ICP%20Specification%20revision%200.7.pdf)|0.7|October 10, 2025|
|Specification|[OCP Open Boot and Management Framework - Interface Consolidation Protocol (OBMF-ICP) Specification](https://github.com/opencomputeproject/ocp-obmf/blob/main/OBMF-ICP%20Specification/OBMF-ICP%20Specification%20revision%200.7.1.pdf)|0.7.1|October 30, 2025|
|Specification|[Universal Serial Bus Device Class Specification for OCP Open Boot and Management Framework - Interface Consolidation Protocol](https://github.com/opencomputeproject/ocp-obmf/blob/main/OBMF-ICP%20over%20USB/OBMF-ICP%20over%20USB%20revision%200.7.pdf)|0.7|October 10, 2025|
|Specification|[Universal Serial Bus Device Class Specification for OCP Open Boot and Management Framework - Interface Consolidation Protocol](https://github.com/opencomputeproject/ocp-obmf/blob/main/OBMF-ICP%20over%20USB/OBMF-ICP%20over%20USB%20revision%200.71.pdf)|0.71|October 30, 2025|
|Specification|[Universal Serial Bus Device Class Specification for OCP Open Boot and Management Framework - Interface Consolidation Protocol](https://github.com/opencomputeproject/ocp-obmf/blob/main/OBMF-ICP%20over%20USB/OBMF-ICP%20over%20USB%20revision%201.0rc.pdf)|1.0 Release Candidate (Work-in-progress)|March 5, 2026|

# Presentations 
|Event| Title | Recording | Slides |
|:---:|:-------:|:-------:|:-------:|
|OCP EMEA Summit 2025|Open Boot and Management Framework - on the mission for Universal- Vendor Agnostic DC-SCM|[Video](https://www.youtube.com/watch?v=-kglIeDtKz0)|[Slides](https://drive.google.com/file/d/1yR9PDAPCEbtwb-RtRBMnCDOY7AoKzDAn/view?usp=drive_link)|
|[OCP Global Summit 2025](https://2025ocpglobal.fnvirtual.app/a/schedule/#;)|Inside the OBMF Workstream: Latest Spec Developments and Roadmap|[Video](https://www.youtube.com/watch?v=Z-cgfYSKJqY) | [Slides](https://drive.google.com/file/d/17qU_Cn0YCdn-2u5ThOqHD_t5-00k7UNJ/view?usp=drivesdk) |
|[OCP EMEA Summit 2026](https://2026ocpemea.fnvirtual.app/a/schedule/)|OBMF for Efficient Management of AI Platforms|[Video](https://www.youtube.com/watch?v=KCY-d4Irxrs)|[Slides](https://drive.google.com/file/d/18x57cqvXWFEJAKuVJaa0ClAzHxiK-tN5/view?usp=drivesdk)|
|[OCP Global Summit 2026](https://www.opencompute.org/events/ocp-summit/2026-ocp-global-summit/recorded-content/)|OBMF Specifications and Workstream Status Update|[Video](https://www.youtube.com/watch?v=HW5A2tnIuSM)|[Slides](https://drive.google.com/file/d/1Qhd3gTs0YK-BRT-8mlaC21fbqChoBJ-L/view?usp=drivesdk)|

# Demos
OBMF Workstream member companies presented a number of demos / prototypes as listed below:
| Company | Demo Information | Presentation Date |
|:---:|:---:|:---:|
| Advanced Micro Devices | [OCP Global Summit 2026 Demo](https://www.youtube.com/watch?v=KynNHATNLhE) | Oct 12-15, 2026|
| Arm Limited | [OCP Global Summit 2026 Demo](https://git.gitlab.arm.com/server_management/PoCs/fvp-poc/-/blob/main/docs/obmf/README.md) | Oct 12-15, 2026|