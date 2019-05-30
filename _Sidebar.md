# LNA Overview and Data Flow

Licensing & Appointments (LNA) is an electronic, automated, standardized exchange of information used to manage producer licensing and appointment information between carriers and distributors by using a flat file which is sent from and to the NSCC.

* ETP receives the LNA file from the NSCC

* ETP sends the data to CTL

* CTL updates MCS 

* MCS will updates CORE at the end of the business day

* Using CORE data, broker-comm will send any confirmations from the previous business cycle on an outbound LNA file back to the NSCC

![](blob:https://finnsylvania.atlassian.net/f79ec209-b5ef-4465-bc5f-bbfd670c5e10)