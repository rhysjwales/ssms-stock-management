# SSMS: Supermarket Stock Management System

A desktop supermarket stock management system, written in **VB.NET** with **Windows Forms** and a **Microsoft Access** database. I designed and built it for my A-level Computing project.

The system models the day-to-day stock work of a supermarket and is split into two Windows applications that share the same database:

- **SSMS 3** is the staff application, used on the shop floor and in the backroom.
- **SSMS Admin** is the manager application, used to manage staff, stock, storage locations and sales data.

## What it does

### Staff application (SSMS 3)

- Staff log in with a username and password, with a forgotten password request screen.
- **Item management:** add, delete and search for products.
- **Binning:** record deliveries into backroom bin locations.
- **Picking:** pick stock from bins to move out to the shop floor, including picking from the sales and inventory area.
- **Counting:** carry out stock counts and count verification.
- **Sales floor:** view and work with stock on the shop floor.
- The logged-in user ID is shown on each screen.

### Manager application (SSMS Admin)

- Manager log in and a personal profile screen.
- **Staff management:** view staff, add new staff, and handle password reset requests.
- **Stock management:** view, add and delete stock records.
- **Backroom management:** manage backroom areas, departments and bins.
- **Shop floor management:** manage sales areas, price changes and verifications.
- **Sales data:** view sales figures, sales averages and order lists.

## Repository structure

```
SSMS 3.sln                  Solution file for the staff application
SMSS 3/                     Staff application project (VB.NET Windows Forms)
  *.vb, *.Designer.vb       Forms and their designer-generated layout code
  *.resx                    Form resources
  Resources/                Icons and banner images
  SSMS_DATABASE.accdb       Microsoft Access database used by the application
  SSMS_DATABASEDataSet.*    Typed dataset for the database
  App.config                Connection strings
SSMS Admin/
  SSMS Admin.sln            Solution file for the manager application
  SSMS Admin/               Manager application project
SSMS_DATABASE.accdb         Copy of the database
.gitignore                  Ignores Visual Studio build output and cache files
```

## Running it

1. Install Visual Studio with the **.NET desktop development** workload, plus the **Microsoft Access Database Engine** (ACE OLE DB provider).
2. Open `SSMS 3.sln` for the staff application or `SSMS Admin/SSMS Admin.sln` for the manager application.
3. Build and run.

The database is copied next to the executable when the project builds, and the application looks for it in `|DataDirectory|`. Some older connection strings in `App.config` and the settings files still point to the original development drives and can be ignored or removed.

### Sample logins

The database contains sample staff records for testing. For example, the manager account is username `a.e01` with password `123`. These are test accounts with fictional details only.

## Notes

- The original project was uploaded with Visual Studio build output and cache files (`bin/`, `obj/`, `.vs/`, `.suo`, `.pdb`, compiled executables). Those have been removed here, and the `.gitignore` keeps them out.
- The sample staff data has been anonymised.
- Passwords are stored as plain text in the database, which was acceptable for an A-level prototype but would not be suitable for a real system. Hashing passwords would be the first improvement.
