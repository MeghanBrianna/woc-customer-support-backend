# Lab 4 – Vibe-Coding Backend Prototype

**Project:** Wasatch Outfitters Collective (WOC)  
**Team:** The Data Collective  
**Track:** Track B – AI & Analytics  
**Developer:** Meghan Stanbrough

## 1. Project Objective

The objective of this prototype was to develop a customer support backend that demonstrates how automation and AI-assisted decision support could improve the way Wasatch Outfitters Collective manages customer inquiries.

The proposed system is designed to organize incoming requests, provide consistent suggested responses, and identify situations that require assistance from a human employee.

## 2. Application Overview

The application was developed using Python and Flask and deployed through Render.

Customers access a web-based support form where they enter their contact information, select a support category, and describe their question or concern.

The backend processes the submitted information and determines how the inquiry should be handled.

## 3. Main Components

### Customer Support Form

The customer-facing interface collects:
- Customer name
- Email address
- Support category
- Description of the issue

### Inquiry Classification

The `analyze_request()` function evaluates the customer's message using predefined keywords.

The system can identify inquiries involving:
- Rental availability
- Class registration
- Late fees
- Repair status
- Other or unclassified questions

### Suggested Responses

After identifying a category, the system provides a predefined response associated with that category.

This demonstrates how a support system could help employees respond to common questions more consistently.

### Human Escalation

The system flags certain inquiries for human review.

Examples include:
- Refund requests
- Customer complaints
- Requests to speak with a manager
- Safety concerns
- Unrecognized questions

This approach demonstrates the importance of human oversight when automated responses may not be sufficient.

### Employee Dashboard

The employee dashboard displays submitted support requests, including:
- Request number
- Customer information
- Assigned category
- Customer message
- Review status

Employees can mark requests as reviewed.

## 4. Technology and Deployment

The following technologies were used:

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| HTML | Page structure and forms |
| CSS | User interface styling |
| Gunicorn | Application server |
| GitHub | Source code repository |
| Render | Application hosting and deployment |

The application is deployed from GitHub through Render.

**Build Command:**
`pip install -r requirements.txt`

**Start Command:**
`gunicorn app:app`

## 5. Testing and Results

The prototype was tested using sample customer support inquiries.

### Test 1: Repair Status

**Sample inquiry:**  
"I need an update on my vehicle repair."

**Expected behavior:**
- Categorized as Repair Status.
- Displays a suggested repair-status response.
- Appears in the employee dashboard.

### Test 2: Refund and Manager Request

**Sample inquiry:**  
"I want a refund and need to speak to a manager."

**Expected behavior:**
- Flagged for human review.
- Displays a message explaining that a team member should review the request.
- Appears in the employee dashboard as requiring attention.

Both test scenarios were successfully demonstrated.

## 6. Limitations

The prototype demonstrates a simplified support workflow and has several limitations:

- It uses predefined keyword rules rather than a live generative AI model.
- Suggested responses come from predefined FAQ content.
- Requests are stored in temporary application memory.
- Requests are lost when the application restarts.
- The employee dashboard does not have authentication.
- The prototype has not been configured for production customer data.

These limitations were accepted to keep the prototype focused on demonstrating the core workflow.

## 7. Future Recommendations

Future development could include:

1. Connecting the backend to a permanent PostgreSQL database.
2. Integrating a generative AI model to handle a wider range of customer questions.
3. Adding employee authentication and role-based access.
4. Improving escalation rules and allowing employees to respond directly.
5. Connecting customer support data to analytics dashboards.
6. Implementing privacy and security controls before handling real customer information.

## 8. Conclusion

The Lab 4 prototype demonstrates a possible approach to improving customer support operations at Wasatch Outfitters Collective.

By combining inquiry classification, suggested responses, and human escalation, the application illustrates how automation could help organize customer service requests while keeping employees involved in situations requiring additional attention.

The completed prototype provides a foundation for future development and integration with the larger WOC AI and analytics solution.
