# Week 2

## A - Spot the error in the recruiting process

![image](https://github.com/Campus-Castolo/M254/assets/125958687/6007990b-523c-49d5-a166-8a0f5d796395)

1. **Missing Branch for Negative Feedback (Feedback Positive?)**:
   - When the feedback is negative, there is no branch or action to continue the process, such as an "Issue Rejection" activity.

2. **Incomplete Connections**:
   - The connection after "Send Date Proposals" is unclear. There should be a clearer connection to "Interview Day".
   - After "Interview Day", there is no activity or event defining the next step.

3. **Missing Events and Endpoints**:
   - There is no end event after "Receive Rejection" and "Receive Job Contract". Each process path should have a clear end event.
   - The "Rejection Sent" event in the lower part is not clearly connected to the rest of the process and ends abruptly.

4. **Unclear Sequence Flows**:
   - The transition from "Date Proposal Accepted?" to "Interview Day" should be more clearly defined.
   - The sequence between "Interview Convincing?" and "Prepare Job Contract" or "Issue Rejection" is unclear and should be made more explicit.

5. **Missing Return Connections**:
   - In the lower diagram, there is no return connection for the case where the candidate is not convincing. This should lead to an "Issue Rejection" activity.

6. **Inconsistent Use of Gateways**:
   - The use of the XOR gateway (exclusive OR) is partially inconsistent and leads to unclear sequence flows. For example, after "Potential Candidate?" in the lower diagram, there should be a clear branch to "Prepare Job Contract" or "Issue Rejection".
