# Introduction

### Background
The Metadata Changelog and Monitoring app is intended to provide metadata logging information on DHIS2 to authorized users. This is done by tracking the edits performed on the metadata so as to know the type of changes made to avoid adverse effects and hold the users accountable. This helps to create a sense of responsibility, and for DHIS2 users to make informed decisions based on the data collected and curated.

### Problem Statement
Ideal: An application that would be able to keep track of all the metadata changes.

Reality: The DHIS2 system only keeps track of the changes last edited, and provides a simple text report of the usage analytics. 

Consequences: It is not possible to hold users accountable for any changes in the DHIS2 system that might be of adverse effect to other data. 

Proposal: Have an application that will be able to keep track of the major metadata changes, and visually represent how the DHIS2 system is put to use.

# User Guide

### Getting Started
Log into your DHIS2 instance. On the Apps Menu, search for the Metadata Audit app.

![Landing Page](https://imagez.to/i/Z9tcFF1W.png)

This page displays all the types of metadata in DHIS2 that are being tracked, with some edit highlights.

To view the history of a specific metadata, navigate to it's location, then click on the _view history_ button. This will redirect you to a new page where the history of the metadata will be displayed.

![History](https://imagez.to/i/qZUEEJtS.png)