---
layout: page
title: Release Notes
hide:
  #- navigation
  #- toc
---

Updated on 04/12/2026

## What's in the Release Notes

Workspace ONE SDK for iOS Release Notes describe the new features and enhancements in each release. This page contains a summary of the new capabilities, issues that have been resolved, and known issues that have been reported in each release.  The Workspace ONE SDK for iOS is a set of tools that incorporates Workspace ONE UEM functionality into custom-built, iOS applications.

## Workspace ONE SDK 26.11.0 for iOS - Dec 2026

### New Features
- Integrated Authentication now supports multiple token providers and certificates. 
- OpenSSL updated to 3.5.9 to address reported vulnerabilities.
- Bug Fixes and Stability improvements.

### Minimum Requirements

- iOS & iPadOS 17+  
- Workspace ONE UEM Console 2410 +
- XCode 27.1+


## Workspace ONE SDK 26.09.1 for iOS - Nov 2026

### New Features
- Apple duo devices support

### Minimum Requirements

- iOS & iPadOS 17+  
- Workspace ONE UEM Console 2410 +
- XCode 27.1+

## Workspace ONE SDK 26.09.0 for iOS - Oct 2026

### New Features
- Dropped iOS 16 support in Workspace ONE SDK
- Added support to block Passwords using the KVP setting
- Added support for the AllowWritingTools KVP to disable Writing Tools
- Updated OpenSSL to version 3.5.8
- Bug Fixes and Stability improvements

### Minimum Requirements

- iOS & iPadOS 17+  
- Workspace ONE UEM Console 2410 +
- XCode 26.1.1+

## Workspace ONE SDK 26.06.0 for iOS - Jul 2026

### New Features
- Upgraded OpenSSL main to 3.5.7 LTS and FIPS to 3.1.2 LTS for security compliance.
- Configurable option for admins to add watermarks seamlessly to designated views with WS1 SDK API.
- Dropped Support for iOS 16 
- Support ability to retrieve seeded email address from the UEM endpoint for identity resolution

### Minimum Requirements

- iOS & iPadOS 17+  
- Workspace ONE UEM Console 2410 +
- XCode 26.1.1+

## Workspace ONE SDK 26.03.0 for iOS - Apr 2026

### New Features
- Updated minimum supported Xcode version to 26.1.1
- Bug Fixes and Stability improvements

### Minimum Requirements

- iOS & iPadOS 16+  
- Workspace ONE UEM Console 2410 +
- XCode 26.1.1+

## Workspace ONE SDK 26.02.0 for iOS - Feb 2026

### New Features
- Updated OpenSSL to version 3.4.4 to strengthen security, improve performance, and ensure compliance with modern cryptographic standards.

### Minimum Requirements

- iOS & iPadOS 16+  
- Workspace ONE UEM Console 2406 +
- XCode 16.4+

## Workspace ONE SDK 26.01.0 for iOS - Jan 2026

### New Features
- Bug fixes and improvements.

### Minimum Requirements

- iOS & iPadOS 16+  
- Workspace ONE UEM Console 2402 +
- XCode 16.4+


## Workspace ONE SDK 25.11.0 for iOS - Nov 2025

### New Features
- Data loss prevention (DLP) based control for Writing Tools.
- Multipart log upload support for third-party applications.
- Bug fixes and improvements.. 

### Minimum Requirements

- iOS & iPadOS 16+  
- Workspace ONE UEM Console 2402 +
- XCode 16.4+


## Workspace ONE SDK 25.08.0 for iOS - Aug 2025

### New Features
- Show a message in screenshot obfuscation while capturing screenshots.
- Bug fixes and improvements.. 

### Minimum Requirements

- iOS & iPadOS 16+  
- Workspace ONE UEM Console 2402 +
- XCode 16.3+


## Workspace ONE SDK 25.06.0 for iOS - Jun 2025

### New Features
- Enhanced certificate refresh flow.
- Enforcing App Passcode Policy with Biometric Authentication.
- Logging enhancements.
- Bug fixes and improvements. 

### Minimum Requirements

- iOS & iPadOS 16+  
- Workspace ONE UEM Console 2310 +
- XCode 16+

## Workspace ONE SDK 25.04.1 for iOS - May 2025

### New Features
- [WS1 iOS SDK with new Workspace ONE domain](https://kb.omnissa.com/s/article/6000872)

### Minimum Requirements

- iOS & iPadOS 16+  
- Workspace ONE UEM Console 2306 +
- XCode 16+


## Workspace ONE SDK 25.04 for iOS - Apr 2025

### New Features
- Integration of OpenSSL 3.4.0 into the SDK with improved security and enhanced FIPS support.
- Obfuscate screenshots and screen recordings for privacy and organization compliance.
- Bug fixes and Stability improvements.

### Minimum Requirements

- iOS & iPadOS 16+  
- Workspace ONE UEM Console 2306 +
- XCode 16+


## Workspace ONE SDK 25.02.1 for iOS - May 2025

### New Features
- [WS1 iOS SDK with new Workspace ONE domain](https://kb.omnissa.com/s/article/6000872)

### Minimum Requirements

- iOS & iPadOS 16+  
- Workspace ONE UEM Console 2306 +
- XCode 16+


## Workspace ONE SDK 25.02 for iOS - Feb 2024

### New Features
- Drop iOS 15 support ([https://kb.omnissa.com/s/article/81271?lang=en_US&queryTerm=Applications Policy](https://kb.omnissa.com/s/article/81271?lang=en_US&queryTerm=Applications%20Policy))
- Localisation updates (Dropping support for Russian language).
- Fix for AppStore upload (https://github.com/euc-releases/iOS-WorkspaceONE-SDK/issues/10).
- Sample application fix to support SwiftUI preview.
- Software currency updates.


### Minimum Requirements

- iOS & iPadOS 16+  
- Workspace ONE UEM Console 2306 +
- XCode 16+


## Workspace ONE SDK 24.11 for iOS - Dec 2024

### New Features
- **Branding update**
    - SDK supports a new logo and splash screens as part of our transition to Omnissa.
    - For the image provided to SDK in the plist, applications should ensure the size of the image is same as the image size in launch screen. This would ensure, launch screen and SDK's loading / blocker screens look similar

- Support for POST requests for SCEP.
- Bug fixes and Stability improvements. 
- Third party library updates.

### Minimum Requirements

- iOS & iPadOS 15+  
- Workspace ONE UEM Console 2306 +
- XCode 15.0.1+


**Note**
    Starting February 2024 (or release 24.2), Workspace ONE SDK for iOS will not be distributed through the My Workspace ONE portal. It will only be distributed as a Swift package and will be available through [Workspace ONE SDK for iOS repo releases](https://github.com/euc-releases/iOS-WorkspaceONE-SDK/releases).

## Workspace ONE SDK 24.09 for iOS - October 2024

### New Features
- End of Support Life for the Tunnel Proxy component of the Omnissa Tunnel solution, part of the Unified Access Gateway platform. Customers should migrate to the Omnissa Tunnel, which supports all the use cases as the Tunnel Proxy component.
- Bug fixes and Stability improvements. 
- Third party library updates.

### Minimum Requirements

- iOS & iPadOS 15+  
- Workspace ONE UEM Console 2302 +
- XCode 15.0.1+

**Note**
    Starting February 2024 (or release 24.2), Workspace ONE SDK for iOS will not be distributed through the My Workspace ONE portal. It will only be distributed as a Swift package and will be available through the following URL https://github.com/euc-releases/iOS-WorkspaceONE-SDK.

## Workspace ONE SDK 24.07 for iOS - September 2024

### New Features

- Stability improvements.
- Third party library updates.

### Minimum Requirements

- iOS & iPadOS 15+  
- Workspace ONE UEM Console 2212 +
- XCode 15.0.1+

**Note**
    Starting February 2024 (or release 24.2), Workspace ONE SDK for iOS will not be distributed through the My Workspace ONE portal. It will only be distributed as a Swift package and will be available through the following URL https://github.com/euc-releases/iOS-WorkspaceONE-SDK.

## Workspace ONE SDK 24.06 for iOS - July 2024

### New Features

- Support for enabling SDK apps to utilize WKWebView for in-app tunneling.
- Bug fixes and stability improvements.
- Third party library updates.

### Known issues

- Workspace ONE SDK 24.04 or earlier had initialization issues after upgrading to iOS 18. This has been fixed in version 24.06.

### Minimum Requirements

- iOS & iPadOS 15+  
- Workspace ONE UEM Console 2212 +
- XCode 15.0.1+

**Note**
    Starting February 2024 (or release 24.2), Workspace ONE SDK for iOS will not be distributed through the My Workspace ONE portal. It will only be distributed as a Swift package and will be available through the following URL https://github.com/euc-releases/iOS-WorkspaceONE-SDK.

## Workspace ONE SDK 24.04 for iOS - May 2024

### New Features
- Stability improvements.
- Third party library updates.

### Minimum Requirements

- iOS & iPadOS 15+  
- Workspace ONE UEM Console 2212 +
- XCode 15.0.1+

**Note**
    Starting February 2024 (or release 24.2), Workspace ONE SDK for iOS will not be distributed through the My Workspace ONE portal. It will only be distributed as a Swift package and will be available through the following URL https://github.com/euc-releases/iOS-WorkspaceONE-SDK.

## Workspace ONE SDK 24.01 for iOS - January 2024

### New Features

- Updated third-party libraries.
- Fixed minor bugs and improved stability.

### Minimum Requirements

Minimum requirements for the Workspace ONE SDK 24.01 for iOS

- OS and iPadOS 15 or later
- Workspace ONE UEM console 2206 or later
- Xcode 14.3 or later

**Note**
    Starting February 2024 (or release 24.2), Workspace ONE SDK for iOS will not be distributed through the My Workspace ONE portal. It will only be distributed as a Swift package and will be available through the following URL https://github.com/euc-releases/iOS-WorkspaceONE-SDK.

### Resolved Issues

We are always working to improve the Workspace ONE SDK for iOS with every release. There are no major bug fixes to report.

### Known Issues

We haven’t identified any notable known issues in this release. If you’re facing problems, reach out to our support team.

## Workspace ONE SDK 23.12 for iOS - December 2023

### New Features

- Bug fixes and stability improvements.
- Updated third-party libraries.

### Minimum Requirements

Minimum requirements for the Workspace ONE SDK 23.12 for iOS

- iOS and iPadOS 15 or later
- Workspace ONE UEM Console 2206 or later
- Xcode 14.0.1 or later

**Note**
    Starting February 2024 (or release 24.2), Workspace ONE SDK for iOS will not be distributed through the My Workspace ONE portal. It will only be distributed as a Swift package and will be available through the following URL https://github.com/euc-releases/iOS-WorkspaceONE-SDK.

### Resolved Issues

We are always working to improve the Workspace ONE SDK for iOS with every release. There are no major bug fixes to report.

### Known Issues

We haven’t identified any notable known issues in this release. If you’re facing problems, reach out to our support team.

## Workspace ONE SDK 23.10 for iOS - October 2023

### New Features

- Enhanced compromise detection for iOS 17 false positives.
- The Workspace ONE SDK for iOS now allows apps to customize log levels.
- Fixed minor bugs and improved stability.
- Updated third-party libraries.

### Minimum Requirements

Minimum requirements for the Workspace ONE SDK 23.10 for iOS

- iOS and iPadOS 15 or later
- Workspace ONE UEM console 2206 or later
- Xcode 14.0.1 or later

### Resolved Issues

We are always working to improve the Workspace ONE SDK for iOS with every release. There are no major bug fixes to report.

### Known Issues

We haven’t identified any notable known issues in this release. If you’re facing problems, reach out to our support team.

## Workspace ONE SDK 23.09 for iOS - September 2023

### New Features

- The SDK can now restrict printing of organizational data from Workspace ONE apps.
- Enhanced the Data Loss Prevention (DLP) feature with the ability to notify admins when the screenshot restriction is violated.
- Fixed minor bugs and improved stability.
- Updated third-party libraries.

### Minimum Requirements

Minimum requirements for the Workspace ONE SDK 23.09 for iOS:

- iOS and iPadOS 14 or later
- Workspace ONE UEM console 2203 or later
- Xcode 14.0.1 or later

### Resolved Issues

We are always working to improve the Workspace ONE SDK for iOS with every release. There are no major bug fixes to report.

### Known Issues

We haven’t identified any notable known issues in this release. If you’re facing problems, reach out to our support team.
