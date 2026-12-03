# PROG Part 2 — Claim Application

An ASP.NET Web Forms coursework application for lecturer salary-claim submission and claim tracking.

## Pages found in the project

- Login
- Home
- Dashboard
- Lecturer Profile
- Submit Claim
- Track Claim Status

## Technology

- C#
- ASP.NET Web Forms
- .NET Framework
- SQL Server / LocalDB
- Visual Studio

## Run locally

1. Install Visual Studio with the ASP.NET and web development workload.
2. Open the solution file.
3. Restore packages from `packages.config`.
4. Configure the database connection for your own LocalDB/database instance.
5. Build and run using IIS Express.

## Security and reliability work required

The inspected claim submission code contains a machine-specific database file path and a fixed example lecturer ID. Replace these with configuration-based database access and the authenticated user's ID. Use parameterised SQL with explicit data types, validate hours/rates server-side, and protect claim pages with authentication and authorization.

Uploaded files should be validated by size and content, assigned generated filenames, and stored outside a directly executable/public directory. Do not commit real claim documents or database credentials.

## Suggested improvements

- Add coordinator-only approval and rejection endpoints.
- Add status history and audit logging.
- Add validation and automated tests.
- Add screenshots showing successful lecturer and coordinator workflows.

No production-readiness or build-success claim is made by this README.
