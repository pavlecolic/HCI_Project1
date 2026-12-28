# Casablanca

Casablanca is a Windows desktop app for a movie rental shop, built in C# and WPF for a Human-Computer Interaction course. Employees use it to find films, create rentals, and record returns. Administrators manage staff, suppliers, and the catalog.

![The Articles screen in dark mode, with six DVDs arranged by cover, title, and rental price](docs/screenshots/catalog.png)

## Interface

| Sign-in | New rental | Employee list in Serbian |
|:---:|:---:|:---:|
| [![Sign-in screen with a language selector](docs/screenshots/login.png)](docs/screenshots/login.png) | [![Rental form showing three selected films and a total of $10.50](docs/screenshots/new-rental.png)](docs/screenshots/new-rental.png) | [![Employee table with Serbian navigation and a selected row](docs/screenshots/employees-sr.png)](docs/screenshots/employees-sr.png) |

- **Role-based navigation.** Employees start in the catalog, labeled **Articles**. Administrators start on the employee list. Each role has its own sidebar.
- **Immediate feedback.** Typing a title filters the catalog. Selecting or deselecting films updates the rental total before submission. Each new rental is due in seven days.
- **Language and appearance.** The flag menu switches between English and Serbian. A separate control switches between light, dark, and colorful themes.

The screenshots use sample records and [poster art bundled with the app](Casablanca/Casablanca/Images/Articles). The SQL seed includes two placeholder titles, so a fresh installation will look different.

## Run locally

Use Windows, a .NET SDK that can build `net7.0-windows`, the .NET 7 Desktop Runtime, and MySQL 8. The project targets .NET 7, which is out of support.

1. On a fresh MySQL instance, run [casablanca.sql](casablanca.sql) to create the schema, then [test_data_1.sql](test_data_1.sql) once to load the demo records. The [database diagram](ER.png) shows how customers, rentals, and articles relate.
2. In [RepositoryBase.cs](Casablanca/Casablanca/Repository/RepositoryBase.cs), set the connection string to your local MySQL account and the `casablanca` database. Keep local credentials out of commits.
3. Open [Casablanca.sln](Casablanca/Casablanca.sln) in Visual Studio with the **.NET desktop development** workload, or run this command from the repository root.

   ```powershell
   dotnet run --project .\Casablanca\Casablanca\Casablanca.csproj
   ```

4. Sign in as `asmith` for the employee view or `jdoe` for the administrator view. The demo passwords are in the `user` insert in [test_data_1.sql](test_data_1.sql).

> **Demo use only.** The application stores passwords in plain text. Use test accounts and fictional customer data.

## Code guide

The app follows the Model–View–ViewModel (MVVM) pattern. [XAML views](Casablanca/Casablanca/View) bind to [view models](Casablanca/Casablanca/ViewModel), and [repositories](Casablanca/Casablanca/Repository) handle MySQL queries. For an example, follow the [rental form](Casablanca/Casablanca/View/UserView/NewRental.xaml) through its [selection and pricing logic](Casablanca/Casablanca/ViewModel/EmployeeVM/NewRentalViewModel.cs) to the [transaction that saves the rental and its items](Casablanca/Casablanca/Repository/RentalRepository.cs).
