# Automated Reporting using MySQL and n8n

## Project Overview

This project demonstrates an end-to-end automated reporting workflow using MySQL and n8n. The workflow extracts employee data from a MySQL database, performs department-wise analysis using SQL, converts the results into an Excel report, and delivers the report through Gmail.

The workflow is configured to execute daily at 7:00 PM IST, reducing repetitive manual reporting tasks.

## Project Objectives

- Automate employee and salary reporting.
- Perform department-wise workforce analysis.
- Extract and aggregate business data using SQL.
- Generate Excel reports automatically.
- Automate email delivery with file attachments.
- Reduce manual effort in recurring business reporting.

## Technologies Used

| Technology | Purpose |
|---|---|
| MySQL Community Server | Database management |
| MySQL Workbench | SQL development and testing |
| SQL | Data extraction and aggregation |
| n8n | Workflow automation |
| Microsoft Excel | Report generation |
| Gmail API | Automated email delivery |
| OAuth 2.0 | Secure email authentication |

## Workflow Architecture

**Schedule Trigger → MySQL → Convert to File → Gmail**

## Workflow Implementation

### 1. Schedule Trigger

- Configured the workflow to execute daily at 7:00 PM IST.
- Enabled scheduled execution to reduce manual intervention.

### 2. MySQL Database Integration

- Established connectivity between the local MySQL database and n8n.
- Tested database connectivity and SQL query execution.
- Used SQL aggregate functions to analyse employee and salary information across departments.

### SQL Query

```sql
SELECT
    department,
    COUNT(*) AS total_employees,
    SUM(salary) AS total_salary,
    ROUND(AVG(salary), 2) AS average_salary,
    MAX(salary) AS highest_salary,
    MIN(salary) AS lowest_salary
FROM employees
GROUP BY department
ORDER BY total_salary DESC;
```

### Key Metrics

| Metric | Description |
|---|---|
| Total Employees | Number of employees in each department |
| Total Salary | Total salary expenditure per department |
| Average Salary | Average employee salary per department |
| Highest Salary | Maximum salary within each department |
| Lowest Salary | Minimum salary within each department |

### 3. Excel Report Generation

- Converted SQL query results into XLSX format using the Convert to File node.
- Generated a structured department-wise employee and salary report.
- Configured binary file output for email attachment.

### 4. Automated Email Delivery

- Integrated Gmail with n8n using OAuth 2.0 authentication.
- Configured email recipients, subject, message and Excel attachment.
- Successfully tested automated report generation and email delivery through manual workflow execution.

## Key Features

- End-to-end reporting automation.
- Daily scheduled SQL execution.
- Department-wise workforce analysis.
- Salary expenditure analysis.
- Automatic Excel report generation.
- Automated email delivery with attachments.
- Secure credential management.
- Reusable workflow architecture.
- Free local deployment using n8n Community Edition.

## Business Use Cases

- HR analytics and workforce reporting.
- Department-wise salary expenditure monitoring.
- Payroll analysis.
- Workforce planning.
- Management reporting.
- Operational efficiency improvement.

The workflow can also be customised for sales, finance, inventory and customer analytics.

## Project Outcome

Successfully developed an end-to-end automated reporting workflow integrating MySQL, n8n, Excel and Gmail.

The workflow enables department-wise employee and salary analysis, generates structured Excel reports and delivers them through email.

Manual end-to-end execution and email delivery have been verified. Daily scheduled execution is configured and pending final scheduled-run validation.

## Limitations

- The local n8n instance and MySQL Server must remain running during scheduled execution.
- An active internet connection is required for email delivery.
- Gmail OAuth credentials must remain valid.
- Scheduled execution cannot occur when the local laptop is switched off.

## Future Enhancements

- Cloud deployment for 24/7 availability.
- Dynamic date-based Excel filenames.
- Automated error notifications.
- Empty dataset validation.
- Multiple report and recipient configurations.
- Integration with Power BI dashboards.
- Centralised reporting automation.

## Skills Demonstrated

- SQL aggregate functions
- MySQL database management
- Data extraction and transformation
- HR analytics
- Business reporting
- Low-code workflow automation
- API integration
- OAuth 2.0 authentication
- Scheduled task automation
- Troubleshooting and problem-solving

## Conclusion

This project demonstrates how SQL, data analytics and low-code automation tools can be integrated to solve real-world business reporting challenges, reduce repetitive manual tasks and improve operational efficiency.
