
# Introduction

This document lays out the development priorities and plans for the Gumtree software version 1.14. The aim of this plan is to provide an overview of works that are committed in the current development iteration cycle. This is a living document and is subject to change based on the project priority.

# Release Schedule

| Phase | Start | End | Release | 
|---|---|---|---|---|
| Planning | May 2025 | Jun 2025 | |
| Iteration 0 | Jun 2025 | Nov 2025 | 1.14.0 |
| Iteration 1 | Dec 2025 | May 2026 | 1.14.1 |
| Iteration 2 | Jun 2026 | Nov 2026 | 1.14.2 |
| Iteration 3 | Dec 2026 | May 2027 | 1.14.3 |
| Iteration 4 | Jun 2027 | Nov 2027 | 1.14.4 |
| End game | Dec 2027 | May 2028 | 1.14.5 | 

# Plan Items

## Koala Instrument Control Workbench

    ▲ Add Gumtree workbench for Koala 2.0.
    ▲ Enable all services on the Gumtree server for Koala instrument.

## Gumtree Server
	
    ▲ Create a data catalog page for the current proposal of each instrument.
    ▲ Provide Gumtree server authentication service. 
    ▲ Make a Homepage for users, which has shortcut to all services provided by Gumtree.
    ▲ Improve Notebook service according to user's feedback.
    ▲ Allow Gumtree client to run script in Gumtree server.
    ▲ Add Python support on Gumtree server.

## Python Scripting in Workbench

    ▲ Validate Python code for Workflow configuration or data collection scripts.

## Real-time Plot

    ▼ Add realtime logging support.

## Time Estimation
	
    ▼ Provide time estimation for TCL scripts.

## SICS Proxy
	
    ▼ Put SICS run queue in the server side.
    ▲ Use ZeroMQ library for communication with SICS.
    ▲ Convert Python script for SICS control to use new communication lib.
    
## Data Treatment
	
    ▼ Add Apache Commons Mathematics lib to Gumtree.
    ▼ Adopt lazy-loading interface for CDMA.

## Instrument Specifics
	
    ▲ Provide Emu calibration scripts.
    ▲ Improve Be Filter workbench features and layout.

## Future Plan
	
    Allow Python debugging in Gumtree workbench. 
    White paper for Gumtree 2.0.

