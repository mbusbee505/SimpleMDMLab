# SimpleMDM Lab

## About This Project

This lab is an end-to-end walkthrough of building a production-style Apple endpoint management environment from scratch using **SimpleMDM**, **Apple Push Notification service (APNs)**, **Apple Business Manager**, and **custom configuration profiles**. The goal was to simulate the kind of work an IT admin or MDM solutions engineer would do when onboarding a fleet of Macs at a small company, from initial enrollment through app deployment, hardening, and ongoing management.

## What This Lab Covers

- SimpleMDM tenant setup, push certificate generation, and APNs trust chain
- Dynamic group targeting based on device attributes
- Disk encryption with FileVault and recovery key escrow to MDM
- Application firewall enforcement
- Managed Software Updates with a deferral window for minor releases
- Passcode and screen lock policy enforcement
- Automatic app deployment with Google Chrome, plus self-service install options for Firefox and Brave
- Custom app packaging for the PDQ Connect agent
- Managed Zoom deployment with enforced sign-in, SSO, and feature restrictions delivered via a managed app config
- Custom configuration profile authoring and upload

## Lab Writeup

Each section below links to a dedicated page with full steps and screenshots.

1. [**Set up the lab environment**](Writeup/01-setting-up-the-lab.md)
	1. Sign up for the SimpleMDM trial
	2. Generate the APNs CSR from SimpleMDM
	3. Sign the CSR through the Apple Push Certificates Portal
	4. Upload the signed certificate back into SimpleMDM
2. [**Build the macOS dynamic group**](Writeup/02-create-dynamic-group.md)
	1. Define the device attribute rules
3. [**Harden the fleet with profiles**](Writeup/03-device-hardening-profiles.md)
	1. FileVault with MDM key escrow
	2. Application Firewall
	3. Managed Software Updates with a 10 day deferral on minor releases
	4. 15 minute screen lock enforcement
4. [**Deploy web browsers**](Writeup/04-deploying-browsers.md)
	1. Auto-install Google Chrome to the dynamic group
	2. Make Firefox and Brave available through Self Service
5. [**Custom app packaging**](Writeup/05-custom-apps.md)
	1. Package the PDQ Connect agent with a placeholder registration token
	2. Package Zoom with a managed app config that:
		  1. Blocks Facebook sign-in
		  2. Disables video reactions
		  3. Forces SSO sign-in
		  4. Disable screenshots
  6. [**Author a custom configuration profile**](Writeup/06-custom-config-profile.md)
	  1. Build a .mobileconfig from scratch
	  2. Upload and assign to the dynamic group

## Repo Contents

| Folder / File | What it is                                                                             |
| ------------- | -------------------------------------------------------------------------------------- |
| `Writeup/`    | Step-by-step lab documentation with screenshots                                        |
| `Profiles/`   | Exported .mobileconfig files for every profile built in the lab                        |
| `CustomApps/` | Custom app definitions, managed config plists, and the placeholder PDQ Connect package |

## Helpful Links

### Admin Portals

- **SimpleMDM admin:** https://a.simplemdm.com
- **Apple Push Certificates Portal:** https://identity.apple.com/pushcert

### Trials and Downloads

- **SimpleMDM free trial:** https://simplemdm.com/pricing/

