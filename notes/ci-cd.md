# CI/CD

CI/CD are two fundamental concepts in software development and DevOps. Their main goal is to **automate the process of code integration, testing, and delivery**, allowing developers to release changes faster, more safely, and more frequently.

CI/CD stands for:

* **CI = Continuous Integration.**
* **CD = Continuous Delivery or Continuous Deployment.**

Let's look at each concept step by step.

### **1. CI – Continuous Integration**

Continuous Integration consists of frequently integrating code changes made by different developers into a shared repository.

Every time a developer uploads code (for example, using `git push`), an automated process is triggered to check whether the code works correctly.

It usually includes:

1. **Code integration:** combining code changes into a shared repository.
2. **Build:** compiling or building the application.
3. **Automated testing:** running automated tests to detect errors.
4. **Code quality checks:** checking the quality of the code.

**Example of a CI workflow**

Developer writes code → Git push → Automated build → Automated tests → Code validated

Main goal: detect errors as early as possible and prevent one developer's changes from breaking other developers' code.

### **2. CD – Continuous Delivery**

Continuous Delivery consists of automating the steps required to ensure that software is always ready to be deployed to production.

After passing the CI tests, the code can move through different environments:

* **Development:** development environment.
* **Testing:** testing environment.
* **Staging:** an environment that simulates production.
* **Production:** the real environment where users interact with the application.

The important difference is that, with Continuous Delivery, the final deployment to production normally requires manual approval.

**Example of a Continuous Delivery workflow**

Development (Developers write code) → Testing (Automated tests)→ Staging (Final validation) → Production (<mark style="color:$warning;">Manual approval may be required</mark> - Release to users)

Main goal: keep the software ready to be released at any time.

### **3. CD – Continuous Deployment**

Continuous Deployment is an evolution of Continuous Delivery.

The difference is that code that passes all the tests is automatically deployed to production, without requiring manual approval.

For example:

* A developer executes `git push`.
* Automated tests are executed.
* If everything works correctly, the code is automatically deployed to production.

**Main goal:** completely automate the software release process.

### **4. Difference between Continuous Delivery and Continuous Deployment**

This difference is very important:

| Concept                | Automatic deployment to production? |
| ---------------------- | ----------------------------------- |
| Continuous Integration | Not necessarily                     |
| Continuous Delivery    | No, normally requires approval      |
| Continuous Deployment  | Yes, automatically                  |

### **5. Most commonly used CI/CD tools**

Here are some tools you should know:

* **Jenkins:** Automation of CI/CD pipelines. It allows you to execute builds, tests, and deployments.
* **GitHub Actions:** Automation directly integrated with GitHub. It allows you to execute workflows when you push code or open a pull request.
* **GitLab CI/CD:** Continuous integration and deployment within GitLab.
* **Docker:** Allows you to package applications and their dependencies into containers.
* **Kubernetes:** Allows you to manage and scale containers across different environments.

### **6. Basic concepts you should know**

<table><thead><tr><th width="155.79998779296875">Concept</th><th>Meaning</th></tr></thead><tbody><tr><td>Repository</td><td>A place where code is stored.</td></tr><tr><td>Git</td><td>A version control system.</td></tr><tr><td>Pipeline</td><td>A sequence of automated tasks.</td></tr><tr><td>Build</td><td>The process of building the application.</td></tr><tr><td>Testing</td><td>Checking that the code works correctly.</td></tr><tr><td>Deployment</td><td>Releasing the application into an environment.</td></tr><tr><td>Environment</td><td>A place where the application runs.</td></tr><tr><td>Rollback</td><td>Returning to a previous version.</td></tr><tr><td>Artifact</td><td>A file or package generated during the build process.</td></tr><tr><td>Monitoring</td><td>Monitoring the application's performance and operation.</td></tr></tbody></table>
