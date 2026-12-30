# Loaner Request

A ServiceNow application for recording equipment loans. Request records capture the borrower, item type, depot, usage location and loan dates. The data model also includes pickup, return and overdue reminder fields.

After import, create a sample request with a start and end date. Check the saved values and inspect the separate Loaner Tasks module with an administrator account. Reminder fields alone do not establish a delivery schedule.

## Import into ServiceNow

1. Use a development instance with Studio access and permission to import applications.
2. In Studio, select **Import From Source Control** and enter `https://github.com/niranjan185/Loaner-Request.git`.
3. Choose the repository’s default branch and an approved Git credential if prompted.
4. Open the imported application and review the table definitions and access controls before adding sample data.

[Source control settings](sn_source_control.properties) identify the application files. The XML records under the application directory belong to the ServiceNow platform.
