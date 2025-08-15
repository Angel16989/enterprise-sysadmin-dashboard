# Microsoft 365 Administration - Greenlight MSP

Daily M365 admin tasks and PowerShell automation scripts I've developed while working at Greenlight MSP.

## Project Background
- **Company:** Greenlight MSP
- **Role:** IT Support Technician
- **Responsibility:** M365 administration for 20+ SMB clients
- **Goal:** Automate routine tasks and improve efficiency

## Daily M365 Tasks
- 👥 User account management across multiple client tenants
- 📧 Mailbox monitoring and quota management
- 🔐 Security and compliance reporting
- 📊 License usage tracking and optimization
- 🛠️ SharePoint and Teams administration

## PowerShell Scripts I've Created
```powershell
# Get all users with large mailboxes
Get-Mailbox | Get-MailboxStatistics | 
    Where-Object {$_.TotalItemSize -gt "5GB"} |
    Select-Object DisplayName, TotalItemSize

# Check inactive users (useful for license management)
Get-MsolUser | Where-Object {$_.LastPasswordChangeTimestamp -lt (Get-Date).AddDays(-90)} |
    Select-Object DisplayName, LastPasswordChangeTimestamp

# Export license report for client billing
Get-MsolUser -All | Where-Object {$_.isLicensed -eq $true} |
    Export-Csv -Path "LicenseReport-$(Get-Date -Format 'yyyy-MM-dd').csv"
```

## Real-World Impact at Greenlight MSP
- Reduced monthly reporting time by 60% through automation
- Improved client satisfaction with faster user provisioning
- Helped identify $2,000+ in unused license costs for clients
- Created standardized processes for the team

## Client Management Experience
- **Manufacturing Company (45 users)** - M365 migration and ongoing support
- **Legal Firm (25 users)** - Compliance and security focus
- **Construction Company (30 users)** - Mobile device management
- **Medical Practice (15 users)** - HIPAA compliance requirements

## Files Available
- 📄 **PowerShell_Automation_Scripts.docx** - Collection of useful scripts
- 📊 **Monthly_Client_Reports.docx** - Template reports we use
- 📋 **M365_Troubleshooting_Guide.docx** - Common issues and solutions

---
*Practical M365 administration experience at Greenlight MSP, managing real client environments and developing automation solutions.*
