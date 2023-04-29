# Project 3 - Threat Hunting

## Introduction

In my project I focused on detecting and emulating APT1 TTPs. The first thing we need to learn about is who is APT1. APT1 or also known as Unit 61398 is a Chinese advanced persistent threat (APT) group that was active back in 2006. APT1 according to many resources referred to them as a group part of the Chinese military. In my opinion it does make sense, because some of the group member retired from their jobs to be part of that group. Which leads to the point that they were getting funded by the Chinese government. APT1 focused on stealing intellectual property, secrets, and sensitive data. According to Mandiant report they targeted many industries, but here is some of them:

- Government agencies
- Telecommunications
- Energy
- Healthcare

One of the famous incident that is related to APT1 is the New York Times breach back in 2013.

## TTPs

Execution:

- T1204.002  User Execution: Malicious File

Privilege escalation:

- T1068 Privilege Escalation
- T1543.003 Create or Modify System Process: Windows Service

OS Credential Dumping:

- T1003.001 OS Credential Dumping: LSASS Memory

Lateral Movement:

- Lateral Tool Transfer