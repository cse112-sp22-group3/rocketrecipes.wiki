Our CI/CD pipeline leverages GitHub Actions. The workflows are located in the `.github/workflows` folder. These workflows generate JSDocs and also run linting tests, unit tests, and E2E tests for the `main` branch as well as incoming PRs from approved collaborators. 

Additionally, there is a badge in the README that shows whether the `main` branch is passing our CI/CD tests.