# Microsoft 365 Admin Dashboard

A simple dashboard I created to help manage our office Microsoft 365 environment and practice PowerShell.

## What It Does
- � View all M365 users and their status
- 📧 Check mailbox sizes and quotas
- 🔐 Monitor sign-in activity
- 📋 Generate basic reports

## Skills I Used
- **PowerShell** - Learning to automate M365 tasks
- **Microsoft 365 Admin Center** - User management
- **HTML/CSS** - Simple web interface
- **Excel** - For report generation

## PowerShell Scripts I Created
```powershell
# Get all users and their mailbox info
Get-Mailbox | Select DisplayName, PrimarySmtpAddress, ProhibitSendQuota

# Check users who haven't signed in recently
Get-AzureADUser | Where-Object {$_.SignInActivity.LastSignInDateTime -lt (Get-Date).AddDays(-30)}

# Export user report to CSV
Get-MsolUser | Export-Csv -Path "UserReport.csv"
```

## What I Learned
- Basic PowerShell commands for M365
- How to connect to Microsoft Graph
- User management best practices
- Simple automation techniques

## Current Features
- ✅ User list with basic info
- ✅ Mailbox size reporting
- ✅ Last login tracking
- ✅ Export to Excel functionality

## Future Plans
- Learn more advanced PowerShell
- Add license management
- Integrate with Teams reporting
- Improve the user interface

---
*This project helped me learn PowerShell and M365 administration while solving real workplace challenges.*
