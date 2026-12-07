## Prompt – US3: Browse active projects

Context: I am building an ASP.NET Core MVC app in C# with SQL Server and
Entity Framework Core. Table Projects: Id, Title, Description, FundingGoal,
Deadline, Status, OwnerId, CreatedAt.

Task: Plan the controller action and Razor view that list all open
projects (Status = "Open"), newest first.

Criteria: Uses only EF Core, no extra NuGet packages. Simple enough for
beginners. Each project shows title, funding goal and deadline.

Output: A step-by-step plan only, with no code yet. List the files to
create or change and what each one does.
## Plan

1. Models/Project.cs
   Create the Project class with the properties Id, Title, Description,
   FundingGoal, Deadline, Status, OwnerId and CreatedAt.

2. Data/ApplicationDbContext.cs
   Add DbSet<Project> Projects so EF Core knows about the table.

3. Migration
   Run "Add-Migration AddProjects" and then "Update-Database"
   to create the table in SQL Server.

4. Controllers/ProjectsController.cs
   Inject ApplicationDbContext through the constructor.
   Create an Index() action that:
   - filters projects where Status == "Open"
   - sorts them by CreatedAt in descending order (newest first)
   - returns the list to the view

5. Views/Projects/Index.cshtml
   Use @model List<Project>.
   Show a table or cards with Title, FundingGoal and Deadline.
   Show the message "No open projects yet" if the list is empty.

6. Navigation
   Add a "Projects" link to _Layout.cshtml.

7. Test
   Add 2–3 test projects with different statuses and dates,
   then check that only the open ones appear, newest first.
