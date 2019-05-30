Behavorial Model

LNA works by using a pre-defined series of transactions. For each LNA transaction sent to SE2 there is an expected action taken, and response sent back, by SE2. This input-action-response defines the behavior of a given LNA implementation.

![](blob:https://finnsylvania.atlassian.net/e7cf2b86-5ae6-49f1-9445-9c6755563c8b)

Below is the complete list of LNA transactions supported by SE2. For each transaction, we will show the action taken, the response, and any known client customizations. We will also detail the behavior for failed scenarios, such as agent not found.

### Distributor Generated Transactions
* Licensing & Appointment Transactions - AI, AA
* Producer Demographic Change Transactions - AD, IC, NA
* IC - Identification Number Change Request
* NA – Name Change Request
### Producer/Appointment Termination Transactions - TA, TR
* TA - Appointment Termination Request
* TR - Producer Termination Request
* License Confirmation
### Training Provider Generated Transactions
* TU - Training Update
### Carrier Generated Transactions
* PR - Periodic Refresh
* AC - Appointment Confirmation