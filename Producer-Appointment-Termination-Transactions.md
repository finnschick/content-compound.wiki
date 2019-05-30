## TA - Appointment Termination Request
_Action taken_

**TA** - Terminate appointments 
If agent is not found? On the ETP confirm sent back to the DTCC, send reject code 1019, transaction status of 'RJ,' transaction reason of 'OT,' with a producer message of "Agent SSN Not Found."


_Response_
For this transaction, SE2 returns the following information:
* Transaction type, transaction status 
* Tax ID
* External ID
* Name
* License State, Resident indicator 
* Appointment Line of Authority (LOA)
     * LOA Status
     * LOA Status Reason
     * LOA Status Date

 

## TR - Producer Termination Request
_Action taken_

**TR** - Change agent status to Terminated.
What if agent is not found? On the ETP confirm sent back to the DTCC, send reject code 1019, transaction status of 'RJ,' transaction reason of 'OT,' with a producer message of "Agent SSN Not Found."


_Response_
For this transaction, se2 returns the following information:
* Transaction type, transaction status
* Tax ID
* External ID
* Name

## License Confirmation
_Action taken_

**LC** - License confirmation. No action taken to update MCS - this is a request to confirm a license. 
What is the agent is not found? On the ETP confirm sent back to the DTCC, send reject code 1019, transaction status of 'RJ,' transaction reason of 'OT,' with a producer message of "Agent SSN Not Found."


_Response_
For this transaction, se2 returns the following information:
* Transaction type, which becomes ‘AC’
* External ID of agent
* License State, and Resident Indicator
* Appointment Line of Authority (LOA)
     * LOA Status
     * LOA Status reason
     * LOA Status date
     * LOA Expiration date