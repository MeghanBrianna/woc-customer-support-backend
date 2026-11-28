# WOC Customer Support Backend

**Project:** Wasatch Outfitters Collective (WOC)  
**Course Project:** IS 3060 – KPMG Group Consulting Project  
**Track:** Track B – AI & Analytics  
**Team:** The Data Collective  
**Developer:** Meghan Stanbrough

## Project Overview

This project is a web-based customer support prototype developed for Wasatch Outfitters Collective. Its purpose is to demonstrate how an organized, AI-assisted customer support workflow could help manage customer inquiries, provide consistent responses, and identify requests that require employee attention.

The application uses a Flask backend and is hosted on Render.

## Features

- **Customer Support Form:** Customers can submit their name, email, support category, and question.
- **Automatic Categorization:** Incoming questions are analyzed and assigned to a support category.
- **Suggested Responses:** The system provides a suggested response based on predefined FAQ information.
- **Human Escalation:** Complaints, refund disputes, safety concerns, and unrecognized questions are flagged for human review.
- **Employee Dashboard:** Employees can view submitted requests and mark requests as reviewed.

## Support Categories

- Rental Availability
- Class Registration
- Late Fees
- Repair Status
- Other / Unclassified
- Human Review Required

## Technology Used

- Python
- Flask
- Gunicorn
- HTML
- CSS
- GitHub
- Render

## Application Links

- **Live Customer Support Center:** https://woc-customer-support-backend.onrender.com/
- **Employee Dashboard:** https://woc-customer-support-backend.onrender.com/admin

## How It Works

1. A customer submits a support request.
2. The backend analyzes the message using predefined keyword rules.
3. The request is assigned a category.
4. A suggested response is generated from the corresponding FAQ information.
5. Requests requiring additional attention are flagged for human review.
6. Employees can view requests in the dashboard and mark them as reviewed.

## Technical Implementation

The application is built with Flask. The `analyze_request()` function evaluates incoming messages, identifies relevant keywords, and determines the appropriate category and response.

The application currently uses temporary in-memory storage for demonstration purposes. This allows requests to appear in the employee dashboard while the application is running.

## Limitations and Future Improvements

This is a functional proof-of-concept, not a production customer support platform.

Current limitations include:

- Responses are generated using predefined rules rather than a live generative AI model.
- Requests are stored temporarily in memory and are not permanently saved.
- The employee dashboard does not currently require authentication.
- The application does not currently integrate with an external customer database.

Future improvements could include:

- Integration with a generative AI service.
- A permanent database for customer requests.
- Employee authentication and access controls.
- More advanced inquiry classification.
- Reporting and analytics to measure response times and customer satisfaction.

## Deployment

The application is deployed through Render using the GitHub repository.

**Build Command:**
`pip install -r requirements.txt`

**Start Command:**
`gunicorn app:app`

---

*Developed as part of the IS 3060 Track B AI & Analytics consulting project.*
