# **YAML (**`.yml`**&#x20;/&#x20;**`.yaml`**) – Interview Cheat Sheet [FROM CHAT GPT] **

A quick reference for understanding YAML, especially for **Playwright automation and GitHub Actions CI/CD** interviews.

## **1. What is YAML?**

**YAML = YAML Ain't Markup Language**

- A human-readable data serialization format.
- Used to define configuration, workflows, pipelines, and application settings.
- Commonly used in GitHub Actions, Azure DevOps, Kubernetes, Docker Compose, and Ansible.
- File extensions: `.yml` or `.yaml` — both are valid.

**Key characteristics:**

- Uses indentation to define structure.
- Uses key-value pairs.
- Indentation matters; use spaces, not tabs.
- No curly braces or semicolons are required.

## **2. Basic YAML syntax**

```yaml
name: Playwright Automation
environment: QA
retries: 2
enabled: true
```

| YAML syntax        | Meaning             |
| ------------------ | ------------------- |
| `name: Playwright` | Key-value pair      |
| `retries: 2`       | Number              |
| `enabled: true`    | Boolean             |
| `# comment`        | Comment             |
| `- item`           | List item           |
| `key:`             | Parent key / object |

## **3. YAML data types**

**String**

```yaml
browser: chromium
environment: "QA Environment"
```

**Number**

```yaml
workers: 4
timeout: 60000
```

**Boolean**

```yaml
headed: true
debug: false
```

**Null**

```yaml
password: null
```

**List / Array**

```yaml
browsers:
  - chromium
  - firefox
  - webkit
```

**Dictionary / Object**

```yaml
test:
  environment: QA
  browser: chromium
  retries: 2
```

**Nested list of objects**

```yaml
users:
  - username: admin
    role: administrator
  - username: tester
    role: viewer
```

## **4. Important YAML syntax rules**

| Rule                            | Example                            |
| ------------------------------- | ---------------------------------- |
| Use spaces for indentation      | Usually 2 spaces                   |
| Avoid tabs                      | Tabs can cause parsing errors      |
| Key-value separator             | `key: value`                       |
| List indicator                  | `-`                                |
| Comments                        | `# comment`                        |
| Strings with special characters | Quote when needed                  |
| Case sensitivity                | `QA` and `qa` are different values |

**Example – Correct indentation**

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Install dependencies
        run: npm ci
```

Incorrect indentation can cause YAML parsing errors or change the structure.

## **5. GitHub Actions – Important YAML structure**

This is particularly important for Playwright automation interviews.

```yaml
name: Playwright Tests

on:
  push:
    branches: [main, master]

  pull_request:
    branches: [main, master]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v6

      - name: Setup Node.js
        uses: actions/setup-node@v6
        with:
          node-version: lts/*

      - name: Install dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps

      - name: Execute tests
        run: npx playwright test

      - name: Upload report
        if: always()
        uses: actions/upload-artifact@v5
        with:
          name: playwright-report
          path: playwright-report/
```

The action versions above are illustrative and match the example we've discussed; verify current versions before using them in a production workflow.

### **Understand each keyword**

| Keyword        | Purpose                                                   |
| -------------- | --------------------------------------------------------- |
| `name`         | Workflow name                                             |
| `on`           | Defines when workflow executes                            |
| `push`         | Trigger when code is pushed                               |
| `pull_request` | Trigger when a PR is created or updated                   |
| `branches`     | Restricts trigger to specific branches                    |
| `jobs`         | Collection of jobs                                        |
| `test`         | Job identifier                                            |
| `runs-on`      | Machine/runner where job executes                         |
| `steps`        | Individual tasks within a job                             |
| `uses`         | Executes a reusable action                                |
| `with`         | Passes input parameters to an action                      |
| `run`          | Executes shell commands                                   |
| `env`          | Defines environment variables                             |
| `if`           | Conditional execution                                     |
| `needs`        | Defines job dependencies                                  |
| `with.name`    | Configures an action input; meaning depends on the action |

## **6. Important GitHub Actions concepts**

**A. Triggers**

```yaml
on:
  push:
  pull_request:
  workflow_dispatch:
  schedule:
    - cron: '0 2 * * *'
```

| Trigger             | When it runs                        |
| ------------------- | ----------------------------------- |
| `push`              | Code is pushed                      |
| `pull_request`      | Pull request event occurs           |
| `workflow_dispatch` | Manually triggered                  |
| `schedule`          | Runs on a scheduled cron expression |

**B. Environment variables**

```yaml
- name: Execute tests
  env:
    TEST_ENV: QA
    BROWSER: chromium
  run: npx playwright test
```

Read these variables in Playwright TypeScript:

```typescript
const environment = process.env.TEST_ENV;
const browser = process.env.BROWSER;
```

**C. Manual environment selection**

```yaml
on:
  workflow_dispatch:
    inputs:
      environment:
        description: Select environment
        required: true
        type: choice
        options:
          - DEV
          - QA
          - UAT
```

Pass the selected value to the test execution:

```yaml
- name: Execute tests
  env:
    TEST_ENV: ${{ inputs.environment }}
  run: npx playwright test
```

**D. Job dependencies**

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Build completed"

  test:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: echo "Tests started"
```

Here, the `test` job runs only after the `build` job succeeds.

**E. Conditional execution**

```yaml
- name: Upload report
  if: always()
  run: echo "Uploading report"
```

Common conditions:

| Condition      | Meaning                              |
| -------------- | ------------------------------------ |
| `success()`    | Previous steps succeeded             |
| `failure()`    | A previous step failed               |
| `always()`     | Run regardless of success or failure |
| `cancelled()`  | Workflow or job was cancelled        |
| `!cancelled()` | Not cancelled                        |

**F. Secrets**

Never hardcode passwords or tokens in YAML.

```yaml
- name: Run tests
  env:
    USERNAME: ${{ secrets.TEST_USERNAME }}
    PASSWORD: ${{ secrets.TEST_PASSWORD }}
  run: npx playwright test
```

Secrets are configured in GitHub repository or environment settings.

## **7. Common YAML expressions**

GitHub Actions uses `${{ }}` to evaluate expressions.

```yaml
${{ github.ref }}
${{ github.actor }}
${{ github.repository }}
${{ inputs.environment }}
${{ secrets.API_TOKEN }}
${{ vars.BASE_URL }}
```

| Expression           | Meaning                         |
| -------------------- | ------------------------------- |
| `github.ref`         | Branch or tag reference         |
| `github.actor`       | User who triggered the workflow |
| `github.repository`  | Repository name                 |
| `inputs.environment` | Manually selected input         |
| `secrets.API_TOKEN`  | Stored secret                   |
| `vars.BASE_URL`      | Repository/environment variable |

## **8. YAML vs JSON vs XML**

| Feature        | YAML                 | JSON                | XML                      |
| -------------- | -------------------- | ------------------- | ------------------------ |
| Readability    | High                 | High                | More verbose             |
| Comments       | Yes                  | No standard support | Yes                      |
| Data structure | Indentation          | Braces/brackets     | Tags                     |
| Common use     | Configuration, CI/CD | APIs, data exchange | Documents, data exchange |
| Syntax         | Less punctuation     | More punctuation    | Opening/closing tags     |

Example of the same data:

**YAML**

```yaml
employee:
  name: John
  experience: 10
```

**JSON**

```json
{
  "employee": {
    "name": "John",
    "experience": 10
  }
}
```

**XML**

```xml
<employee>
  <name>John</name>
  <experience>10</experience>
</employee>
```

## **9. Interview questions – Quick revision**

Try answering these without looking at the answers.

**Self-test: 14 interview questions**

0/14 reviewed

**1. What is YAML?**

Reveal answer

**2. What is the difference between .yml and .yaml?**

Reveal answer

**3. Why is indentation important in YAML?**

Reveal answer

**4. What is the difference between uses and run?**

Reveal answer

**5. What is the purpose of the on keyword?**

Reveal answer

**6. What is the purpose of runs-on?**

Reveal answer

**7. What is the difference between jobs and steps?**

Reveal answer

**8. What is the purpose of needs?**

Reveal answer

**9. How do you pass environment variables to Playwright tests?**

Reveal answer

**10. How do you trigger a workflow manually?**

Reveal answer

**11. How do you securely pass credentials?**

Reveal answer

**12. What does if: always() do?**

Reveal answer

**13. What is npm ci?**

Reveal answer

**14. Can two jobs run in parallel?**

Reveal answer

Reveal all answersReset

## **10. What to remember for a Playwright interview**

Focus on these topics in this order:

1. YAML syntax – indentation, lists, objects, data types.
2. GitHub Actions workflow structure – `name`, `on`, `jobs`, `steps`.
3. `uses` vs `run`.
4. Environment variables and passing parameters to tests.
5. GitHub Secrets and secure credential handling.
6. Job dependencies using `needs`.
7. Conditional execution using `if`.
8. Workflow triggers – push, pull request, manual, scheduled.
9. Test reports and artifacts.
10. CI execution – `npm ci`, browser installation, test execution.

**Interview tip:** Be prepared to explain your actual Playwright pipeline from code commit to test execution, report generation, and artifact upload. Understanding that end-to-end flow is more valuable than memorizing YAML keywords.
