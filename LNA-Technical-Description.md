## a. Filename
LNA files from the NSCC have a specific file naming convention, it can be useful to understand this convention when looking for and using LNA test files.

Example file name from production: SIAC.P0873.P.D190214.C03

 

**LNA filename structure**
![](blob:https://finnsylvania.atlassian.net/b0f235bb-2311-43fa-aa81-ae2c96a35d3d)

## b. File transmission and location
Transmission times outbound from the NSCC (from the NSCC to se2) are set for production and test (PSE) regions. Below is the LNA-specific schedule, and the link for the transmission schedule document from the DTCC website, as of 4-26-2019.

 

**LNA DTCC transmission times**

| LNA | Production Inbound | Trans per Day | Production Outbound | PSE Region Inbound | Trans per Day | PSE Region Outbound |
| -------------- |:--------------:|:--------------:|:--------------:|:--------------:|:--------------:| --------------:|
| Licensing and Appointments Carrier to Distributor Distributor to Carrier | Monday through Saturday: 1:00a to midnight | 5 | Monday through Saturday: 7:00a, 10:00a, 1:00p, 4:00p, 7:00p | Monday through Friday: 1:30a to midnight | 3 | Monday through Friday: 10:00a, 1:00p, 4:00p |

[DTCC Transmission Processing Time](https://finnsylvania.atlassian.net/wiki/spaces/SP/pages/4227206/DTCC+Transmission+Processing+Time)

Both test and production LNA files from the NSCC are first loaded to an ETP watch folder at SE2. Once the file is processed by ETP, it is given a name extension and loaded to a backup folder. The graphic below shows names and locations for the carrier Forethought, other carriers will have a slightly different path in broker-comm.

**LNA files & folders - Forethought**
![](blob:https://finnsylvania.atlassian.net/53a89634-b7f8-4b1a-b149-7e190216eb98)

**Links for use:**

ETP Staging 
ETP Backup 
ETP Confirms 
BC Staging 
BC Backup 
BC Confirms 

## c. File format and layout
The LNA file follows a specific layout, defined and owned by the DTCC. This layout is updated periodically (once or twice per year), and can be found at the below link. Also attached is the most recent layout as of 3-12-2019.
[DTCC Record Layouts](https://finnsylvania.atlassian.net/wiki/spaces/SP/pages/4259959/Record+Layouts+%7C+DTCC)