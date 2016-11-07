
# Introduction

This document lays out the development priorities and plans for the Gumtree software version 1.12. The aim of this plan is to provide an overview of works that are committed in the current development iteration cycle. This is a living document and is subject to change based on the project priority.

# Release Schedule

To be discussed.

# Plan Items

## Gumtree Server
	
    ▲ Implement communications between Gumtree server and Client. ✔ 1.12.1
    ▲ Provide E-logbook service for Quokka. ✔ 1.12.3
    
## Process event data with Gumtree Python scripts

    ▲ Make reduction script for Pelican. **X**
    ▼ Run real-time scripts in server side. ✔ 1.12.2
    ▼ Provide online data reduction for Kowari, Echidna and Taipan. ✔ 1.12.4


## Real-time Plot

    ▼ Add automatic logging feature. 
    ▼ Add drag-n-drop SICS component feature. ✔ 

## Time Estimation
	
    Provide time estimation for TCL scripts. 
    Publish time estimation on status servers of all instruments. 
    ▼ Dynamically adapt the time estimation. ✔ 

## SICS Proxy
	
    ▼ Reload Hipadaba model when reconnecting to SICS. **X**
    ▼ Automatically re-launch Gumtree server when Sics is restarted. ✔ 1.12.5
    
## Multi-Sample Workflow

    Provide Workflow script for Bilby. ✔ 1.12.4
    Implement and deploy Kookaburra MSW. 

## Python
	
    ▲ Build a Gumtree workbench that support Python debugging. 
    ▲ Provide data treatment scripts for Be Filter. ✔ 
    Review and update Python interface of SICS module. ✔ 
    Update fitting interface. ✔ 1.12.2


## Future Plan
	
    Instrument model feature. 
    White paper for Gumtree 2.0.

# Release Table

| Phase | Start | End | Duration | Release | 
|---|---|---|---|---|---|
| Planning | 07/12/2015 | 11/12/2015 | 1w | |
| Iteration 0 | 14/12/2015 | 22/01/2016 | 5w | 1.12.0 |
| Iteration 1 | 25/01/2016 | 26/02/2016 | 5w | 1.12.1 |
| Iteration 2 | 29/02/2016 | 01/04/2016 | 5w | 1.12.2 |
| Iteration 3 | 04/04/2016 | 19/05/2016 | 6w | 1.12.3 |
| Iteration 4 | 20/05/2016 | 30/06/2016 | 6w | 1.12.4 |
| Endgame | 04/07/2016 | 22/07/2016 | 3w | 1.12.5 |  
| Service Pack 1 | | 14/09/2016 |  | 1.12.6 | 
| Service Pack 2 | | 21/10/2016 |  | 1.12.7 | 