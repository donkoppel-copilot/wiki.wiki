The Checkmate application allows users to easily manage tasks related to any Salesforce object using a component based user interface.  Checklist templates support task dependencies and role-based assignments.  Templates can be used to create checklists on Opportunities, Accounts or any configured object, where tasks are assigned to team members based on role, and due dates are dynamically populated.

**Package Install**

This component can be installed using this [package install link](https://login.salesforce.com/packaging/installPackage.apexp?p0=04t6g000008C1Pi)  v1.634

Configuration

The component is metadata driven. Complete the following steps to enable the component for an object within your org:

1. Edit the Opportunity Lightning page; Drop the Task Checklist Component on the page
2. Go to **Setup **--> **Company Settings** --> **Business Hours**
3. Create a new set of Business Hours (don’t update your default)
    **Name**: Checklist Business Hour
    **Timezone**: GMT
    Un-check Saturday and Sunday as working days
4. Go to **Setup **--> **Object Manager**
    Go to **Fields and Relationships** on the Checklist Task Object
    Select the **Assigned Role** field; add picklist values for Roles defined within your org
5. Go to **Setup **--> **Customer Metadata**
    Select Manage Checklist Role Object
    Click New
    Populate values for Opportunity Team Member, or another object used to define Roles
