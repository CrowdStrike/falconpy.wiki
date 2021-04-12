![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)

![PyPI - Downloads](https://img.shields.io/pypi/dm/crowdstrike-falconpy)
[![Twitter URL](https://img.shields.io/twitter/url?label=Follow%20%40CrowdStrike&style=social&url=https%3A%2F%2Ftwitter.com%2FCrowdStrike)](https://twitter.com/CrowdStrike)

# Welcome to the FalconPy SDK Wiki 
This wiki is focused on documenting the FalconPy SDK for the CrowdStrike Falcon OAuth2 API.

## What is the FalconPy SDK for?
The FalconPy SDK contains a collection of Python classes that abstract CrowdStrike Falcon OAuth2 API interaction, 
removing duplicative code and allowing developers to focus on just the logic of their solution requirements. 

## SDK Contents
This SDK provides two distinct methods for interacting with the CrowdStrike Falcon OAuth2 API.
+ Service Classes, representing a single service collection, with methods defined for every available operation.
+ The Uber Class, which provides a single harness for interacting with the entire API, covering every available operation within every service collection.

> Examples for interacting with service classes are shown when available. Uber class examples are shown for all operations.

### Service collections with available service classes
There are currently 24 service classes defined that provide an interface to individual service collections within the CrowdStrike Falcon OAuth2 API. 

> There are 10 additional service classes planned that will cover remaining available service collections. 
> Customers needing to access service collections that are not covered by one of the existing service classes 
> may make use of the Uber class in order to access these service collections.

| Service Collection | Purpose |
| :--- | :--- |
| [Cloud Connect AWS](cloud-connect-aws) | Falcon Discover for Cloud and Containers - Amazon Web Services |
| [CSPM Registration](cspm-registration) | CrowdStrike Falcon Horizon API |
| [Custom IOA](custom-ioa) | CrowdStrike Custom Indicators of Attack API |
| [Detects](detects) | CrowdStrike Detections API |
| [Device Control Policies](device-control-policies) | CrowdStrike Device Control API |
| [Event Streams](event-streams) | CrowdStrike Event Streams API |
| [FalconX Sandbox](falconx-sandbox) | CrowdStrike Falcon Sandbox API |
| [Firewall Management](firewall-management) | CrowdStrike Firewall Management API |
| [Firewall Policies](firewall-policies) | CrowdStrike Firewall Policy Management API |
| [Host Group](host-group) | CrowdStrike Host Groups API |
| [Hosts](hosts) | CrowdStrike Hosts API |
| [Incidents](incidents) | CrowdStrike Incidents and Detection Monitoring API |
| [Intel](intel) | CrowdStrike Threat Intel API |
| [IOCs](iocs) | CrowdStrike Custom Indicators of Compromise API |
| [OAuth2](oauth2) | CrowdStrike OAuth2 Token API |
| [Prevention Policy](prevention-policies) | CrowdStrike Prevention Policy API |
| [Quick Scan](quick-scan) | CrowdStrike Quick Scan API |
| [Real Time Response](real-time-response) | CrowdStrike Real Time Response (RTR) API |
| [Real Time Response Admin](real-time-response-admin) | CrowdStrike Real Time Response (RTR) Administration API |
| [Sample Uploads](sample-uploads) | CrowdStrike Sample Uploads API |
| [Sensor Download](sensor-download) | CrowdStrike Sensor Download API |
| [Sensor Update Policy](sensor-update-policies) | CrowdStrike Sensor Policy Management API |
| [Spotlight Vulnerabilities](spotlight-vulnerabilities) | CrowdStrike Spotlight API |
| [User Management](user-management) | CrowdStrike User and Roles API |

### Service collections only available via the Uber class
| Service Collection | Purpose |
| :--- | :--- |
| [D4C Registration](d4c-registration) | Falcon Discover for Cloud and Containers - Azure / GCP |
| [Installation Tokens](installation-tokens) | CrowdStrike Installation Token API |
| [Falcon Complete Dashboard](falcon-complete-dashboard) | CrowdStrike Falcon Complete Dashboard API |
| [Falcon Flight Control (MSSP)](mssp) | CrowdStrike Falcon Flight Control API |
| [MalQuery](malquery) | CrowdStrike Malquery API |
| [IOA Exclusions](ioa-exclusions) | CrowdStrike Indicators of Attack Exclusions API |
| [ML Exclusions](ml-exclusions) | CrowdStrike ML Exclusions API |
| [Overwatch Dashboard](overwatch-dashboard) | CrowdStrike Falcon Overwatch Dashboard API |
| [Sensor Visibility Exclusions](sensor-visibility-exclusions) | CrowdStrike Sensor Visibility Exclusions API |
| [Zero Trust Assessment](zero-trust-assessment) | CrowdStrike Zero Trust Assessment API |

## Installation
![Project Status: Active – The project has reached a stable, usable state and is being actively developed.](https://www.repostatus.org/badges/latest/active.svg)
![PyPI](https://img.shields.io/pypi/v/crowdstrike-falconpy)
![PyPI - Implementation](https://img.shields.io/pypi/implementation/crowdstrike-falconpy)
![PyPI - Python Version](https://img.shields.io/pypi/pyversions/crowdstrike-falconpy)
![PyPI - Wheel](https://img.shields.io/pypi/wheel/crowdstrike-falconpy)

More details regarding installation can be found at [Installation, Upgrades and Removal](Installation-Upgrades-and-Removal).

## Basic usage
The following two examples show interaction with the Cloud Connect AWS service collection using the service class and the uber class.
For more detailed examples, please review the service collection wiki pages and the [Samples Collection](../tree/main/samples).
If you still have questions, feel free to reach out to us on the [discussion board](../discussions).
+ [Basic Service Class usage](Basic-Service-Class-Usage)
+ [Basic Uber Class usage](Basic-Uber-Class-usage)

Additionally, code samples are added to the project as the are developed.
- [Code samples](../tree/main/samples)

## CrowdStrike FalconPy is completely _free_
This is free and unencumbered software released into the public domain.

Anyone is free to copy, modify, publish, use, compile, sell, or
distribute this software, either in source code form or as a compiled
binary, for any purpose, commercial or non-commercial, and by any
means.

In jurisdictions that recognize copyright laws, the author or authors
of this software dedicate any and all copyright interest in the
software to the public domain. We make this dedication for the benefit
of the public at large and to the detriment of our heirs and
successors. We intend this dedication to be an overt act of
relinquishment in perpetuity of all present and future rights to this
software under copyright law.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
IN NO EVENT SHALL THE AUTHORS BE LIABLE FOR ANY CLAIM, DAMAGES OR
OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE,
ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR
OTHER DEALINGS IN THE SOFTWARE.

For more information, please refer to <https://unlicense.org>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
![PyPI - License](https://img.shields.io/pypi/l/crowdstrike-falconpy)
