# DVLD - Driving License Management

A Windows desktop app for a driving license office. Clerks log in, register people,
take applications for new licenses, book and record the vision, written and street
tests, and issue, renew, replace, detain and release licenses. Each service is
recorded as an application with its own fee.

## What it does

- Keeps one record per person (national number, contact details, photo). People must be
  at least 18 when they are added.
- A person can have only one open application per license class, and can't apply for a
  class they already hold an active license in.
- Tests run in order: the written test can only be booked after passing the vision test,
  and the street test only after passing the written test. Only one open appointment per
  test is allowed, and a passed test can't be booked again.
- Booking a test after failing it creates a "retake test" application, so the person pays
  the retake fee on top of the test fee. Once a result is saved the appointment is locked
  and the pass/fail result can't be changed.
- After all three tests are passed the license is issued. The first license also creates
  the person's driver record. Expiry is set from the license class's validity period.
- Renewal only works on an active license that has already expired. It deactivates the old
  license and issues a new one, charging the application fee plus the class fee.
- Replacing a lost or damaged license issues a new card with the same expiry date and no
  license fee, only the application fee.
- A license can be detained with a fine. Releasing it charges the release application fee
  plus the fine.
- International licenses can only be issued from an active class 3 license,
  one active international license per person, valid for one year.
- Application types, test types and their fees can be edited. Users can be added,
  deactivated and given new passwords; inactive users can't log in.

## How it's built

C# and Windows Forms on .NET Framework 4.8, with SQL Server through ADO.NET. The solution
has three projects:

- `DVLD` - the Windows Forms UI.
- `DVLD_Buisness` - business classes such as `clsLicense` and `clsLocalDrivingLicenseApplication`.
- `DVLD_DataAccess` - SQL queries against the database.

## Running it

1. Restore `DVLD_DataAccess/dbBackup/DVLD.bak` in SQL Server as a database named `DVLD`.
2. Change the connection string in `DVLD_DataAccess/clsDataAccessSettings.cs` to match your server.
3. Open `DVLD/DVLD.sln` in Visual Studio and run the `DVLD` project. It starts at the login screen.
   Person photos are copied to `C:\DVLD-People-Images\`, which the app creates if needed.
