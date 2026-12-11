# Abstract - Guia de Implementação do Registro de Imunobiológico Administrado (RIA) da RNDS v1.0.0

## Abstract

### Introduction

The Implementation Guide for the Immunobiological Administration Record (RIA) of the [National Health Data Network (RNDS)](https://www.gov.br/saude/pt-br/composicao/seidigi/rnds) provides guidance for the standardized exchange of immunization information in Brazil. It is intended for health authorities at the state, municipal, and Federal District levels, healthcare organizations, software developers, and system integrators responsible for connecting local health information systems to the RNDS. This guide defines the information structures and technical specifications for representing and submitting immunization records using the [HL7 FHIR R4 standard](https://hl7.org/fhir/R4/). 

### Contextualization

The RNDS is Brazil's national interoperability platform for the Unified Health System (SUS) data ecosystem. It enables the secure and standardized exchange of health information across healthcare services, supporting continuity of care, health surveillance, and healthcare management while observing requirements for data security, privacy, and integrity.

The guide specifies the Routine Immunobiological Administration Record (RIA-R), which supports the recording of vaccine doses administered as part of the National Immunization Schedule and relevant clinical studies. The information model includes patient identification, the healthcare establishment and professional, the administered product, manufacturer, batch, dose, administration date, route, injection site, and vaccination strategy. It also addresses the transcription of historical vaccination records and additional clinical information required in specific vaccination contexts.

The computational model represents immunization documents as FHIR Bundles containing profiled Composition and Immunization resources, with Condition resources used to represent clinical indications when applicable. The guide describes the associated extensions, terminology bindings, and examples needed to support consistent implementation and validation. Credentialing, authentication, security, and service integration guidance helps implementers prepare their systems to exchange these records with the RNDS.

By standardizing immunization records, the RIA supports the availability of individual vaccination histories and the consistent interpretation of data across health information systems. This contributes to continuity of care, immunization monitoring, and the use of reliable information for planning and evaluating vaccination activities throughout Brazil.

