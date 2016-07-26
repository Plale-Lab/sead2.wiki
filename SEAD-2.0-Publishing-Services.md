# SEAD 2.0 Publishing Services

Source repository for SEAD 2.0 publishing services. SEAD 2.0 is funded in large part by a grant from the National Science Foundation.  

The primary components of the SEAD 2.0 suite are:  
* Curbee: a lightweight publishing workflow; 
* PDT: a mongoDB repository of People, Data, Things used by the publishing services; 
* SEAD Matchmaker:  recommendation tool that selects repositories for deposit using information from PDT; 

Services suite for a hybrid HPC storage server/repository that accepts deposits from the SEAD services.  Used to develop IU SEAD Cloud at Indiana University, and a test HPC storage server/repository solution that runs at the National Data Service at NCSA.

SEAD create data services designed to meet the needs of sustainability science research.
* reliable cyber-infrastructure
* enhanced ability to manage, integrate, share, curate, and preserve data

SEAD enables to curate, shares and preserves/publish data via any number of repositories.

SEAD provides a way to:
* gather data, organize and curate data
* create an entity called a Research Object(RO), which will be preserved long term in a data repository
* match those the data to repositories
* In future we are hoping to track lineage, or provenance of the RO's

## Research Object Anatomy

<img src="https://github.com/Data-to-Insight-Center/sead2/blob/master/docs/ro_anatomy.png" width="80%" height="80%" />

## SEAD Component Overview

<img src="https://github.com/Data-to-Insight-Center/sead2/blob/master/docs/sead_components.png" width="80%" height="80%" />

Project spaces enable users to:
* Readily Drop Active Data into a Project Space
* Harvest metadata
* Collaborative curation
* Organize data into Research Object
* Link Datasets Together - link research objects, creators, collections etc.
* Get recommendations from Matchmaker
* Send Research Objects for publishing

## Curbee
simple Java based publishing pipeline, keeps track of published objects, extracts minimal metadata, forms a metadata object for DataONE harvesting
Support multiple repositories

Repositories:
Preserve data long-term reliably


