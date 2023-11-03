#ACCESS

- [[#Developer Setup Instructions|Developer Setup Instructions]]
	- [[#Developer Setup Instructions#1. Clone the Repository|1. Clone the Repository]]
	- [[#Developer Setup Instructions#2. Install and Setup Poetry|2. Install and Setup Poetry]]
	- [[#Developer Setup Instructions#3. Install Railway CLI and Setup Environment|3. Install Railway CLI and Setup Environment]]
	- [[#Developer Setup Instructions#4. Install and setup PostgreSQL|4. Install and setup PostgreSQL]]
		- [[#4. Install and setup PostgreSQL#Step 1: Download and Install PostgreSQL|Step 1: Download and Install PostgreSQL]]
		- [[#4. Install and setup PostgreSQL#Step 2: Verify Installation|Step 2: Verify Installation]]
		- [[#4. Install and setup PostgreSQL#Step 3: Start PostgreSQL|Step 3: Start PostgreSQL]]
		- [[#4. Install and setup PostgreSQL#Step 4: Access PostgreSQL Terminal|Step 4: Access PostgreSQL Terminal]]
		- [[#4. Install and setup PostgreSQL#Step 5: Create a Database and User|Step 5: Create a Database and User]]
		- [[#4. Install and setup PostgreSQL#Step 6: Configure PostgreSQL for Prisma|Step 6: Configure PostgreSQL for Prisma]]
		- [[#4. Install and setup PostgreSQL#Step 7: Secure and Manage Credentials|Step 7: Secure and Manage Credentials]]
		- [[#4. Install and setup PostgreSQL#Additional Notes:|Additional Notes:]]
	- [[#Developer Setup Instructions#5. Database Setup and Migration|5. Database Setup and Migration]]
	- [[#Developer Setup Instructions#6. Editor Setup: Visual Studio Code (VS Code)|6. Editor Setup: Visual Studio Code (VS Code)]]
		- [[#6. Editor Setup: Visual Studio Code (VS Code)#Step 1: Install Visual Studio Code|Step 1: Install Visual Studio Code]]
		- [[#6. Editor Setup: Visual Studio Code (VS Code)#Step 2: Install Recommended Extensions|Step 2: Install Recommended Extensions]]
		- [[#6. Editor Setup: Visual Studio Code (VS Code)#Step 3: Configure Python Interpreter|Step 3: Configure Python Interpreter]]
		- [[#6. Editor Setup: Visual Studio Code (VS Code)#Step 4: Configure Linting and Formatting|Step 4: Configure Linting and Formatting]]
		- [[#6. Editor Setup: Visual Studio Code (VS Code)#Step 5: Workspace Settings|Step 5: Workspace Settings]]
		- [[#6. Editor Setup: Visual Studio Code (VS Code)#Step 6: Source Control Integration|Step 6: Source Control Integration]]
		- [[#6. Editor Setup: Visual Studio Code (VS Code)#Step 7: Debugging Configuration|Step 7: Debugging Configuration]]
- [[#Prod Setup|Prod Setup]]
- [[#Detailed Instructions|Detailed Instructions]]
- [[#Detailed Instructions#Railway setup|Railway setup]]
- [[#Original Notes|Original Notes]]


### Developer Setup Instructions

#### 1. Clone the Repository

Start by cloning the project repository from your version control system.

```bash
git clone [Your Repository URL]
cd [Your Project Directory]
```

Make sure to replace `[Your Repository URL]` and `[Your Project Directory]` with your repository's actual URL and the name of the directory it creates.

#### 2. Install and Setup Poetry

Poetry is a tool for dependency management and packaging in Python.

- Install Poetry by following the instructions on the [official installation page](https://python-poetry.org/docs/#installation).

After installing Poetry, set up the project's dependencies:

```bash
poetry install
```

This command reads the `pyproject.toml` file in your repository and installs all necessary dependencies.

#### 3. Install Railway CLI and Setup Environment

Railway CLI is used to manage Railway projects and their environment variables.

- Install the Railway CLI by following the instructions in the [official documentation](https://docs.railway.app/develop/cli).

After installing the Railway CLI, link it to your project and switch to the development environment:

```bash
railway link [Your Project ID]
railway environment dev-local
```

Make sure to replace `[Your Project ID]` with your actual Railway project ID.

#### 4. Install and setup PostgreSQL

##### Step 1: Download and Install PostgreSQL

1. Visit the official PostgreSQL download page at [PostgreSQL Download](https://www.postgresql.org/download/), and select the installer for your operating system.

2. Execute the downloaded installer and follow the instructions. Keep note of the `postgres` user password and the port number (default is 5432).

##### Step 2: Verify Installation

1. Open the terminal or command prompt and enter `psql --version` to ensure PostgreSQL is installed correctly.

##### Step 3: Start PostgreSQL

1. PostgreSQL typically starts automatically upon installation on Windows.
2. On macOS and Linux, if not already running, start it with `pg_ctl -D /usr/local/var/postgres start`.

##### Step 4: Access PostgreSQL Terminal

1. Access the PostgreSQL interactive terminal with `psql postgres`.

##### Step 5: Create a Database and User

1. Within the PostgreSQL terminal, execute the following commands to create your 'admin' user and 'access_db' database:

   ```sql
   CREATE ROLE admin WITH LOGIN PASSWORD 'securepassword';
   CREATE DATABASE access_db OWNER admin;
   ```

   Replace `'securepassword'` with a secure password of your choice.

##### Step 6: Configure PostgreSQL for Prisma

1. Configure the `DATABASE_URL` in your environment or Prisma schema file:

   For a `.env` file, add:

   ```
   DATABASE_URL="postgresql://admin:securepassword@localhost:5432/access_db"
   ```

   In your Prisma schema (`schema.prisma`):

   ```prisma
   datasource db {
     provider = "postgresql"
     url      = env("DATABASE_URL")
   }
   ```

   Remember to replace `admin`, `securepassword`, and `access_db` with the details you set earlier.

##### Step 7: Secure and Manage Credentials

- **Never commit** your `.env` file or any other file containing sensitive credentials to version control. Use a global `.gitignore` file to exclude `.env` files from your repositories.
- Always manage your credentials securely, using environment variable management tools like Railway for different development, staging, and production environments.

##### Additional Notes:

- PostgreSQL is an advanced open-source relational database system. It's known for robustness, performance, and standards compliance.
- Prisma interacts with PostgreSQL through a connection string provided by the `DATABASE_URL` environment variable or directly in the Prisma schema. It uses this URL to perform database migrations, generate queries, and map database records to application code.

By following these steps, you set up a PostgreSQL database tailored for a development environment, complete with a user and database ready to be utilized by Prisma in your applications.

#### 5. Database Setup and Migration

From within a Poetry shell, perform the database setup and migration:

```bash
poetry shell
# Now within the shell, set up and migrate the database using Prisma commands
prisma migrate dev --name init
# Optionally seed the database if you have a seeding script
python seed_database.py
```

This step assumes that you have a Prisma schema file and potentially a Python script for seeding the database (`seed_database.py`).

#### 6. Launching the Application

should be, poetry run dev
- this will execute 
```bash
# from within the poetry shell since we're using poetry run
railway run uvicorn ...
```

#### 7. Editor Setup: Visual Studio Code (VS Code)

##### Step 1: Install Visual Studio Code
If you haven't already, download and install VS Code from the [official website](https://code.visualstudio.com/).

#####  Step 2: Install Recommended Extensions
VS Code has a rich marketplace of extensions. For development with Python and Prisma, the following extensions are recommended:

- **Python**: Provides enhanced support for Python with features like IntelliSense, linting, debugging, code navigation, code formatting, refactoring, variable explorer, test explorer, and more.
- **Prisma**: Adds syntax highlighting, formatting, auto-completion, and linting for `.prisma` files.
- **Pylance**: Offers fast and feature-rich language support for Python.
- **EditorConfig for VS Code**: Helps maintain consistent coding styles for multiple developers working on the same project across various editors and IDEs.
- **GitLens**: Enhances the built-in Visual Studio Code Git capabilities.

To install an extension, open the Extensions view by clicking on the Extensions icon in the Activity Bar on the side of the window or by pressing `Ctrl+Shift+X`, and then search for the extensions listed above and install them.

##### Step 3: Configure Python Interpreter
To configure VS Code to use the Python interpreter provided by Poetry:

1. Open the command palette with `Ctrl+Shift+P`.
2. Type “Python: Select Interpreter” and select it.
3. Choose the interpreter that matches your project's virtual environment. It should look something like `Python 3.x ('your-project-name': poetry)`.

If the Poetry environment does not automatically appear in the list, you can manually find the path by running `poetry env info -p` in the terminal and then enter it into VS Code when prompted.

##### Step 4: Configure Linting and Formatting
Poetry can manage linters and formatters like `flake8`, `mypy`, and `black`. If you’ve installed these with Poetry, configure VS Code to use them:

1. Go to the settings (`Ctrl+,`).
2. Look for `Python Linting` and set the path to the tools as the ones managed by Poetry (you may need to specify the full path as found in the Poetry virtual environment).
3. Do the same for `Python Formatting`.

##### Step 5: Workspace Settings
For a consistent development environment, it is a good practice to use workspace settings:

1. Go to the settings (`Ctrl+,`), then click on the “Workspace” tab.
2. Configure your workspace settings, such as Python path, default terminal, editor tab size, and more.
3. Consider creating a `.vscode/settings.json` file within your project to share these settings with other collaborators.

##### Step 6: Source Control Integration
VS Code has built-in support for Git, allowing you to perform Git operations directly within the editor:

1. Access the Source Control view by clicking on the Source Control icon in the Activity Bar or by pressing `Ctrl+Shift+G`.
2. Log in to your Git account if prompted.
3. Use the interface to stage changes, commit, push, pull, and manage branches.

##### Step 7: Debugging Configuration
To set up debugging in VS Code:

1. Go to the Run view by clicking on the Run icon in the Activity Bar or by pressing `Ctrl+Shift+D`.
2. Click on “create a launch.json file”.
3. Select Python and configure the launch settings to suit your project.

This launch configuration file tells VS Code how to start your program and can include Python path, arguments to pass to the Python interpreter, and more.

By following these steps, you should have a well-configured development environment within VS Code, tailored for Python development with Poetry and Prisma support.


### Prod Setup 


## Original Notes

- Install postgreSQL yourself
- clone the repo
- install railway CLI
- install prisma-python CLI
- run script - should be accessible from the pyproject.toml
	- **ENV VARIABLES**: 
		- Railway CLI - pull environment variables for Dev
		- I think Railway Dev env can setup all the environment variables to point to and from local instances of things. 
		- So imagine DB_URL => localhost:blahblah so as long as you setup your database locally correctly, you're good.
	- **Poetry Python Venv management**
		- Poetry install
		- Poetry Shell ?? (or do I want to do this afterward? - no I need it for prisma python script)
	- **DB SETUP**: 
		- prisma db? + Prisma migrate - sets up the database connection + migrates the schema ... I think
		- Seed the database - just a python script that uses prisma calls to seed the DB 
	- **Uvicorn server launches FastAPI** :
		- Uvicorn --reload or something like this
- Setup IDE or Editor