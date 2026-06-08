# Predictive IT Monitoring – ServiceNow Project

## Project Overview

The Predictive IT Monitoring application is developed in ServiceNow to monitor IT asset health and predict possible system failures based on resource usage metrics like CPU, Memory, and Disk usage.

The project automatically identifies critical assets, updates their risk status, triggers alerts using Flow Designer, and displays analytics using Reports and Dashboards.

# Features

* IT Asset Health Management
* CPU, Memory, and Disk Usage Tracking
* Automatic Risk Prediction
* Failure Status Detection
* Business Rule Automation
* Email Notification Flow
* Reports and Dashboard Visualization
* Predictive Monitoring System

# Technologies Used

* ServiceNow Platform
* Business Rules
* Flow Designer
* Reports
* Dashboards
* Platform Analytics

# Modules Implemented

## 1. IT Asset Health Table

Custom table created to store:

* Asset Name
* Asset Type
* CPU Usage
* Memory Usage
* Disk Usage
* Network Status
* Risk Level
* Status

## 2. Business Rule Automation

A Business Rule automatically:

* Sets Risk Level = Critical
* Sets Status = Failure Predicted

When:

* CPU Usage >= 90

## 3. Flow Designer

A flow was created to:

* Detect Critical Risk assets
* Send email notification to IT Team
* Trigger immediate alert action

## 4. Reports Created

* Assets by Risk Level – Pie Chart
* CPU Usage by Asset – Bar Chart
* Failure Predicted Assets – List Report
* Asset Status Summary – Donut Chart

## 5. Dashboard

A dashboard named:

### Predictive IT Monitoring Dashboard

was created to visualize:

* Critical assets
* CPU usage trends
* Failure predictions
* Asset status summary

# Sample Workflow

1. User updates CPU Usage to 95
2. Business Rule triggers automatically
3. Risk Level changes to Critical
4. Status changes to Failure Predicted
5. Flow Designer sends alert notification
6. Dashboard updates reports automatically

# Project Outcome

This project demonstrates how ServiceNow can be used for:

* Predictive IT Operations
* Automated Monitoring
* Risk Detection
* Real-Time Reporting
* IT Asset Management
* 
# Screenshots Included

* IT Asset Health Records
* Business Rule Configuration
* Flow Designer
* Reports
* Final Dashboard
* 
# Author

## Bathula Anusha

B.Tech CSE
CMR Engineering College
ServiceNow Developer Learner
