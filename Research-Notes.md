scenarios.
2 users, one asociated with reports (different security)
Reports (cognos, qlik, google docs)
Gameboards exposed them..


COGNOS-> MONGODB

3 Reports (viewewd by different users). bank example
loan officer: data for customers he supervised
data analyst: data for ALL customers
manager of branch: all accounts in his branch (profitability of his branch)

distinguish from source data, report, enterprise applications based on source data and SECURITY

enterprise app different than datasource


Classic ETL (JUST SOURCE DATA) WORKING AT THE SOURCE LEVEL IS NOT SATISFACTORY
 WHY IT IS IMPORTANT TO LPOOK AT THE REPORTING DATA LEVEL?


PERFORMANCE LOGS---- DOCUMENT IT!
     SUGGESTION HOW TO RUN IT MANY TIMES

EXECUTION LOGS....FOR UI TESTING

2 possibilities for papers:
1. The scenario is the contribution itself
2. matching technologies with scenarios

DATA FROM HETEROGENEOUS APPLICATIONS

3 APPROACHES:
1. sources into mongo (no security, only a snaphot)
2. Teeid (problem with security synch...)
3. Theia (problem is that we obtained a read-only version of the reports)
 - Theia has connectors to APPS