# Expense Tracker

A Windows desktop app for recording, editing, and categorizing expenses. Amounts are shown in SEK.

## Run from a fresh clone

Install the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) on Windows. From the repository root, run:

```powershell
dotnet build "Expense Tracker.slnx"
dotnet run --project "Expense Tracker.csproj"
```

You can also open `Expense Tracker.slnx` in Visual Studio with the .NET desktop development workload installed.

The solution includes its Visual Basic category library, so a separate checkout is not needed. For a standard local build, the app creates a SQLite database at `Data/expenses.db` on first launch. That file is ignored by Git and should be backed up separately if you want to keep your data.
