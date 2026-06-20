# Identity-Threat-Analyst-Agent-by-Inspira

Building a custom Microsoft Security Copilot agent to perform evidence-driven identity threat investigations for Microsoft Entra ID, Microsoft Defender for Identity, and Microsoft Sentinel.

# Description

The Identity Threat Analyst Agent is a deterministic, read-only Microsoft Security Copilot custom agent designed to investigate identity compromise scenarios across Microsoft Entra ID, Microsoft Defender for Identity, and Microsoft Sentinel.

The agent analyzes risky users, sign-in activities, MFA events, Conditional Access policies, privilege exposure, token abuse, and identity-related alerts to determine whether an account has been compromised and assess associated risks.

The agent behaves like an experienced identity security analyst by applying evidence-based reasoning, identity telemetry correlation, MITRE ATT&CK mapping, and blast radius analysis to generate structured identity investigation reports suitable for SOC operations and incident response workflows.

# Business Requirements

- Standardized identity investigation workflows for SOC operations.
- Faster detection and analysis of identity compromise scenarios.
- Improved analyst consistency and investigation quality.
- Evidence-driven risk assessment and remediation guidance.
- Read-only and production-safe architecture.
- Reduced manual effort for identity investigations.
- Improved visibility into identity threats and privilege exposure.

# Prerequisites

- An active Microsoft Security Copilot environment.
- Access to Microsoft Security Store / Security Copilot custom agents.
- Microsoft Entra ID access.
- Microsoft Defender for Identity access.
- Microsoft Sentinel workspace (recommended).

## Required Security Copilot Skillsets

- Generic
- Fusion
- Sentinel
- M365
- Entra ID

## Permissions

- Read permissions to Microsoft Entra ID resources.
- Read permissions to Microsoft Defender for Identity.
- Read permissions to Microsoft Sentinel resources.
- Appropriate Security Copilot workspace permissions.

# Setup Guide

## Step 1: Access Microsoft Security Copilot

- Sign in to Microsoft Security Copilot.
- Open the Security Store.
- Search for Identity Threat Analyst Agent by Inspira.
- Select the custom agent published by Inspira Enterprise.

## Step 2: Install the Agent

- Select Set up.
- Review required permissions.
- Begin the installation process.

## Step 3: Grant Required Permissions

Ensure access exists to:

- Microsoft Entra ID
- Microsoft Defender for Identity
- Microsoft Sentinel
- Required Security Copilot skillsets

Verify that the user or service context has read permissions.

## Step 4: Validate Required Skillsets

Ensure the following skillsets are enabled:

- Generic
- Fusion
- Sentinel
- M365
- Entra ID

## Step 5: Complete Configuration

- Finish the setup process.
- Verify that the agent is visible in the workspace.
- Confirm that the agent is enabled.

# Running the Agent

## Option 1: Run Manually

Provide one of the following inputs:

- User Principal Name (UPN)
- User Object ID
- Microsoft Sentinel Incident ID
- Identity-related alert

The agent automatically:

- Retrieves identity telemetry.
- Analyzes risky sign-ins and risk events.
- Evaluates MFA and Conditional Access posture.
- Detects privilege exposure and token abuse.
- Performs blast radius analysis.
- Maps findings to MITRE ATT&CK.
- Generates structured investigation reports.

## Option 2: Trigger-Based Execution

The agent can be integrated into:

- Logic Apps
- SOC automation pipelines
- Event-driven Security Copilot workflows
- Identity response workflows

# Input Requirements

## Accepted Inputs

- User Principal Name (UPN)
- User Object ID
- Microsoft Sentinel Incident ID
- Defender for Identity alert
- Identity investigation request

# Investigation Workflow

The agent performs:

- Identity context retrieval.
- Sign-in analysis.
- Risk event investigation.
- MFA analysis.
- Conditional Access evaluation.
- Privilege exposure analysis.
- Token abuse assessment.
- Lateral movement assessment.
- Blast radius analysis.
- MITRE ATT&CK mapping.
- Confidence scoring.
- Recommendation generation.

# Output Structure

Every successful execution produces a structured identity investigation report containing:

- Executive Summary
- Identity Risk Assessment
- Sign-in Activity Analysis
- Risk Events and Alerts
- Privilege Exposure Assessment
- Conditional Access Evaluation
- Token and MFA Abuse Analysis
- Blast Radius Assessment
- MITRE ATT&CK Coverage
- Critical Evidence
- Recommendations
- Final Verdict

# Verdict Types

The agent classifies identities into one of the following categories:

- Confirmed Compromise
- Likely Compromised
- Suspicious Activity Observed
- Benign Activity

# Security and Architecture Guardrails

- Read-only enforcement.
- No account disable actions.
- No session revocation.
- No user modification.
- No fabricated evidence.
- Evidence-based reasoning.
- Transparent investigation logic.
- Production-safe architecture.

# Supported Use Cases

- Identity compromise investigations.
- Risky user analysis.
- MFA bypass investigations.
- Token theft investigations.
- Conditional Access gap assessments.
- Privilege escalation investigations.
- Lateral movement investigations.
- Insider threat investigations.
- SOC analyst assist for L1, L2, and L3 workflows.
- Identity-focused threat hunting.

# Intended Outcome

The Identity Threat Analyst Agent enables organizations to accelerate identity investigations, improve analyst productivity, and provide evidence-driven identity compromise assessments while maintaining a secure, read-only architecture suitable for enterprise SOC and identity security operations.
