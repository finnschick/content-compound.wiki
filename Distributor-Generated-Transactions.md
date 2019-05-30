## Licensing & Appointment Transactions - AI, AA
_Action taken_

**AI** - Initial Appointment Request. This transaction will load a new agent to MCS and populate their appointment information.
What if they are already in the system? On the ETP confirm sent back to the DTCC, send reject code 1019, transaction status of 'RJ,' transaction reason of 'OT,' with a producer message of "Agent Already Exists." 

**AA** – Additional Appointment. This transaction will add any additional appointments to an agent in MCS. What if they are not in the system? If the agent is not found, ETP will change this AA transaction to type ‘AI’ and proceed as an AI transaction. On the ETP confirm sent back to the DTCC, send reject code 1019, transaction status of 'RJ,' transaction reason of 'OT,' with a producer message of "Agent SSN Not Found."

 

_Response_
For these two transactions, SE2 returns the following information:

* Transaction type, ‘AC’

* External ID of agent

* License State, and Resident Indicator

* Appointment Line of Authority (LOA)

     * LOA Status

     * LOA Status reason

     * LOA Status date

     * LOA Expiration date

 
_Client customization_
For Global Atlantic, we do not confirm the Pennsylvania appointments, as PA is a “restricted state,” which means it is not a just-in-time* appointment. The PA appointment needs to be manually changed to Active status by the Operations team using an external website & then updating the appointment status to ‘Active’ in MCS. Per Global Atlantic, we suppress Pennsylvania for PS/PD LoA status on the return file. Status AC is returned only when the appointment is active with the state of Pennsylvania.

_*”just-in-time” is a processing term for appointments which are made active when new business comes in, until such time they are Pending. Each appointment costs the carrier a fee, so to save money some states are put into a status of Pending/Cannot Sell, and the appointment approval is a manual process when new business comes in._

 

## Producer Demographic Change Transactions - AD, IC, NA
_Action taken_

**AD**- Address Change. Update the address and/or communication information in MCS. This information will be designated as Home or Business.
What if the agent is not found? On the ETP confirm sent back to the DTCC, send reject code 1019, transaction status of 'RJ,' transaction reason of 'OT,' with a producer message of "Agent SSN Not Found."


_Response_
Confirmation of accepted changes is not expected.


## IC - Identification Number Change Request
_Action taken_

**IC** - Update the agent identification number information in MCS. 
What if agent is not found? On the ETP confirm sent back to the DTCC, send reject code 1019, transaction status of 'RJ,' transaction reason of 'OT,' with a producer message of "Agent SSN Not Found."

_Response_
Confirmation of these changes will not be sent.


## NA – Name Change Request
_Action taken_
Update name information in MCS.
If agent is not found? On the ETP confirm sent back to the DTCC, send reject code 1019, transaction status of 'RJ,' transaction reason of 'OT,' with a producer message of "Agent SSN Not Found." 


_Response_
Confirmation of these changes will not be sent.