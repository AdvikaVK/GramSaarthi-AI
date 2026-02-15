# Requirements Document

## Project Information
**Project Title:** GramSaarthi AI – Offline Voice-Based Public Service Assistant

## Scope

This document defines the functional and non-functional requirements of GramSaarthi AI. It outlines system capabilities, operational constraints, and success criteria for deployment in rural and low-connectivity environments.

**Team Name:** AIians

**Team Members:**
- Advika Raviraj (Team Leader)
- Aadhyashree S Acharya
- Hari Priya P
- Clayton Mervin Pereira

## Problem Statement

Millions of people in rural India miss government welfare schemes and essential public services due to low literacy, language barriers, limited internet access, and complex digital portals. Heavy dependence on middlemen often leads to misinformation, exploitation, and exclusion.

## Proposed Solution

GramSaarthi AI is an offline, voice-first AI assistant deployed at village-level access points. Users interact using their local language to receive personalized and step-by-step guidance on government schemes, healthcare services, employment opportunities, and emergency assistance. The system works without smartphones, literacy, or continuous internet connectivity.

## AI Components

- Speech-to-Text model optimized for low-resource Indic languages
- Text-to-Speech system for natural regional voice output
- AI-based eligibility prediction engine to match households with relevant government schemes
- Crisis detection model trained to identify distress signals from voice inputs
- Context-aware recommendation system for hyper-local information delivery

## Target Users

- Rural households
- Low-literacy populations
- Women, elderly, and marginalized communities
- Regions with low or no internet connectivity

## Functional Requirements
- The system shall support natural voice interaction in regional Indic languages
- The system shall provide voice-only responses with no dependency on text interfaces
- The system shall function offline with periodic synchronization when connectivity is available
- The system shall create and maintain household profiles through voice-based interactions
- The system shall identify eligible government schemes based on household data
- The system shall explain benefits, required documents, and application steps via voice guidance
- The system shall detect crisis situations such as health emergencies, job loss, or crop failure
- The system shall provide immediate guidance, helpline numbers, and nearby service information
- The system shall deliver hyper-local information relevant to the user's village or locality

## Non-Functional Requirements
- The system shall be accessible without reading, typing, or smartphone skills
- The system shall prioritize privacy with local-first data storage and minimal data retention
- The system shall be reliable on low-cost, low-power hardware
- The system shall scale to support 100+ households per deployed unit
- The system shall ensure secure handling of user data and require consent before any data sharing

## Constraints
- The solution must run on low-cost hardware such as Android devices or Raspberry Pi
- The solution must support multiple Indic languages
- The solution must operate effectively in offline or low-bandwidth environments

## Success Criteria
- Increased awareness and enrollment in government welfare schemes
- Reduced dependency on intermediaries and middlemen
- Faster and clearer access to public services and emergency support
- Positive adoption and trust from rural communities
