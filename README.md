# Azure SQL Database lab for T-SQL practice: free-tier setup with AdventureWorksLT

SQL data analyst practice environment: a free-tier Azure SQL Database loaded with Microsoft's AdventureWorksLT sample data, connected from VS Code on a Mac. Built in Sydney (Australia East) to practise Transact-SQL for the Microsoft data certification path (Power BI Data Analyst, then Fabric Data Engineer).

## Problem

I needed a real SQL Server-family database to practise T-SQL joins, aggregates and window functions on, without paying for it and without a Windows machine.

## Approach

- Created the database in the Azure portal using the SQL database free offer (General Purpose, serverless, 2 vCores, 32 GB).
- Set the free-limit behaviour to auto-pause until next month, so overage billing is disabled and the cost stays at $0.
- Created a logical server in Australia East with Microsoft Entra-only authentication.
- Switched the database from a blank database to the sample data (AdventureWorksLT).
- Added my client IP to the firewall; TLS 1.2 on a public endpoint.
- Connected from VS Code with the SQL Server (mssql) extension.

## Results

- The review page showed a cost of $0.00 before deployment.
- The database came up Online with free vCore seconds being tracked.
- First query, `SELECT * FROM SalesLT.Product`, returned the product data. The `SalesLT.Customer` table and others are available for practice.
- Five problems found and fixed (below).

## Problems and fixes

| Problem | Cause | Fix |
| --- | --- | --- |
| Server field cleared after switching to Advanced configuration | The form resets when you switch modes | Set the server details again |
| Database would have had no tables | The free-offer default is a blank database | Changed "Use existing data" to Sample |
| Query editor error: X-CSRF-Signature header could not be validated | Browser blocking cookies the portal's Query editor needs | Connected with VS Code and the mssql extension instead |
| Error 35: server not found | The manually typed connection did not reach the server | Used "Browse Azure" in VS Code to pick the server directly |
| Connection timeout in the post-login phase | The serverless database was auto-paused and needed time to wake up | Raised the connect timeout and retried |

## What I learned

- Serverless free-tier databases auto-pause, so the first connection of a session can time out while the database wakes up. Raising the timeout is the fix, not a reconfiguration.
- Browser privacy settings can break the portal's Query editor; a desktop client is a reliable alternative.
- Cost control is a setting you choose up front: with overage disabled the database pauses instead of billing.
- Relevance to operations and supply chain work: the same setup gives me a safe place to practise the queries behind delivery, stock and cost reporting.

## Skills demonstrated

Azure SQL Database, T-SQL, SQL Server, VS Code mssql extension, Microsoft Entra ID authentication, firewall and network configuration, cloud cost control, troubleshooting connection errors, data analyst, SQL.

## Credits

AdventureWorksLT is a Microsoft sample database. Setup followed Microsoft's free Azure SQL Database offer.

## Learning progress

Microsoft Learn modules completed so far (Nov 2026), each with a Microsoft Learn achievement badge:

- [Introduction to Transact-SQL](https://learn.microsoft.com/api/achievements/share/en-us/ShahzaibNaeem-3998/NEYAVMZF?sharingId=D425EAF489873CC9)
- [Sort and filter results in T-SQL](https://learn.microsoft.com/api/achievements/share/en-us/ShahzaibNaeem-3998/2SQ54MWV?sharingId=D425EAF489873CC9)
- [Combine multiple tables with JOINs in T-SQL](https://learn.microsoft.com/api/achievements/share/en-us/ShahzaibNaeem-3998/YK7DUBLR?sharingId=D425EAF489873CC9)
- [Write Subqueries in T-SQL](https://learn.microsoft.com/api/achievements/share/en-us/ShahzaibNaeem-3998/97HEWKLU?sharingId=D425EAF489873CC9)
- [Use built-in functions and GROUP BY in Transact-SQL](https://learn.microsoft.com/api/achievements/share/en-us/ShahzaibNaeem-3998/NEYJ4EDF?sharingId=D425EAF489873CC9)
- [Query and modify data with Transact-SQL](https://learn.microsoft.com/api/achievements/share/en-us/ShahzaibNaeem-3998/97HSH57U?sharingId=D425EAF489873CC9) (learning path)
- [Create tables, views, and temporary objects](https://learn.microsoft.com/api/achievements/share/en-us/ShahzaibNaeem-3998/97H6V4GU?sharingId=D425EAF489873CC9)

These are course completion badges, not certifications.


## Next

Practise joins, GROUP BY and window functions on the SalesLT tables as part of the 24-week plan, starting with the Microsoft Learn T-SQL modules.

Contact: LinkedIn only.
