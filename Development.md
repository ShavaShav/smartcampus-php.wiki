# Laravel
Laravel is a PHP development framework that makes it easier to develop our backend. It provides things like database modeling, migrations and seeding, testing, routing, authentication, etc.

See ["Laravel 5.1 Documentation"](https://laravel.com/docs/5.1/) for detailed information on using the framework. 5.1 is what myWeb uses, and is a LTS release so there is a lot of support online for it.

# Workflow
Check out ["Understanding the GitHub Flow"](https://guides.github.com/introduction/flow/).

Before starting a task, create an issue for it if non-existent, assign it to yourself. This should keep people from duplicating work, and let team members know what you are working on.
Please assign the issue a label (story, bug, etc), give it an estimate (hours of work expected), and a milestone. This supports our agile charts.

Don't worry about overwriting `master`, it's a protected branch so all pushes have to be tested and reviewed by a team member first.
Make new branches for each feature/fix you're working on, and commit/push regularly. Open a pull request on GitHub when you're ready to merge back into `master`

# Continuous Integration
Every pull request and push is tested using TravisCI, by running the PHPUnit tests for the API. This ensures we don't break existing features, as long we write tests for them.
The builds can be seen [here](https://travis-ci.org/SmartCampusUWindsor/smartcampus-api)

# Agile tools
Install the [ZenHub extension](https://www.zenhub.com/extension) for your browser. This gives you built in "Boards" (a Kabana board) and "Reports" (burndown, etc) tabs.