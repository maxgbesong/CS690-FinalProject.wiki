This document explains how to replicate the development environment for the project.

# SDK & Tools

Install [.NET SDK Version 10](https://dotnet.microsoft.com/en-us/download/visual-studio-sdks).

Install [Git](https://git-scm.com/).

# Clone the Repository

Clone the repository using the following command: `git clone https://github.com/maxgbesong/CS690-FinalProject`

# Testing

1. Change to the project with the following command: `cd FinalProject/FinalProject`
2. Run the tests with the following command: `dotnet test`

# Running

1. Enter the project repository using the following command: `cd FinalProject/FinalProject`
2. Run the project using the following command: `dotnet run`

# Making a Release

1. In the solution directory, use the following command: `dotnet publish`
2. In the publish folder, create a zip file of the executable using the following command: `zip -r FinalProject *`
3. Create a new release on GitHub with the appropriate version number and notes.