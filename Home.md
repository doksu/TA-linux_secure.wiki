# TA-linux_secure

Linux Secure Technology Add-On (TA) for Splunk

This app provides field extractions and normalisation to the Common Information Model for /var/log/secure and /var/log/auth.log (linux_secure sourcetype). It is intended to replace the security-relevant aspects of the Splunk Add-on for Unix and Linux (Splunk_TA_nix).

---

### OVERVIEW

- Release notes
- Support and resources

### INSTALLATION AND CONFIGURATION

- Requirements
- Installation
- Configuration

---

### OVERVIEW

#### Release notes

##### About this release

Version 0.1.x of TA-linux_secure is compatible with:

| Splunk Enterprise versions | 6.3+ |
| --- | --- |
| Platforms | Platform independent |
| Vendor Products | Linux |
| Lookup file changes | None |

##### Fixed issues

Version 0.1.1 of TA-linux_secure fixes the following issues:

- Duplicate app FIELDALIAS
- Sourcetype missing in linux_secure_ids eventtype

##### Known issues

- None

#### Support and resources

Please post questions at <https://answers.splunk.com>, however this app is provided as is with no warranty, implied or otherwise; please see the LICENSE document for more information. Feedback about possible improvements and good news stories of how this app has helped your organisation are most welcome.

## INSTALLATION AND CONFIGURATION

### Requirements

#### Hardware requirements

- None

#### Software requirements

To function properly, TA-linux_secure requires the following software:

- Splunk Enterprise 6.3+

### Installation

Simply install this app on your search head, but be sure to remove the Splunk_TA_nix app prior.

### Configuration

No configuration is required.