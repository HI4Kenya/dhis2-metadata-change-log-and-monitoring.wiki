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

![Landing Page](./landing-page.PNG)

This page displays the types of metadata in dhis2 that one would like to track. It also shows two highlights;

1.The recent highlight. This shows the most latest updates perfomed on the metadata,the time it was edited and the user that made the changes.

2.The popular highlight. This shows the most edited metadata,the number of edits made and the user that made the changes.
