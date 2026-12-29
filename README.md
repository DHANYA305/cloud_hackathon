# 🛡️ PR Guardian – CI/CD Infrastructure Security Scanner

**Identify infrastructure misconfigurations before they reach production.**

PR Guardian is a lightweight CI/CD security solution that scans Infrastructure as Code (IaC) changes in GitHub Pull Requests for predefined insecure configuration patterns. It helps developers identify potential security risks early in the development lifecycle by providing actionable feedback directly on pull requests.

Developed during a **Cloud Hackathon**, PR Guardian secured **3rd place among 36 participating teams**.

---

## 🚨 Problem Statement

Infrastructure misconfigurations can expose cloud resources to security threats, including unrestricted network access, publicly accessible resources, and disabled security controls.

Detecting these issues only after deployment can increase security risks and remediation costs.

PR Guardian addresses this problem by inspecting infrastructure-related changes during the pull request review process.

## 💡 Solution

PR Guardian integrates with GitHub through its REST API to:

- Fetch pull request details and changed files.
- Inspect available file patches for predefined insecure patterns.
- Identify potential infrastructure security misconfigurations.
- Post security feedback directly as pull request comments.
- Submit commit status updates to GitHub.

This enables developers to receive security feedback before merging their changes.

## 🏗️ System Architecture

```text
       Developer
           |
           v
    GitHub Pull Request
           |
           v
     PR Guardian UI
           |
           v
    Node.js + Express
           |
           v
      GitHub REST API
           |
           v
  Fetch PR Details & File Patches
           |
           v
    Security Pattern Scanner
           |
           v
  Identify Potential Misconfigurations
           |
           v
       Scan Results
           |
       +---+---+
       |       |
       v       v
   PR Comment  Commit Status
       |       |
       +---+---+
           |
           v
    Developer Feedback
```

## ⚙️ Tech Stack

| Technology | Purpose |
|---|---|
| Node.js | Backend runtime |
| Express.js | REST API and server-side logic |
| JavaScript | Application and scanning logic |
| Axios | HTTP requests to GitHub REST API |
| GitHub REST API | Pull request data, comments and commit statuses |
| HTML & CSS | User interface |
| Render | Application deployment |

## 🔍 Security Checks

The scanner uses predefined text-based patterns to flag potential security issues, including:

| Security concern | Example pattern |
|---|---|
| Unrestricted network access | `0.0.0.0/0` |
| Public resource exposure | `public = true` |
| Disabled encryption | `encryption = false` |
| Disabled logging | `logging = false` |
| Potential hardcoded credentials | `password` |

*These are pattern-based indicators, not complete semantic security validations.*

## 🔄 Workflow

1. **Pull Request Input:** The developer provides the repository and pull request details through the application.
2. **GitHub Integration:** The Express backend communicates with GitHub using Axios and the GitHub REST API.
3. **File Retrieval:** Pull request details and changed file patches are retrieved.
4. **Security Scanning:** Available patches are inspected against predefined security patterns.
5. **Result Reporting:** Potential issues are identified and reported.
6. **GitHub Feedback:** The backend posts comments and submits a commit status against the relevant commit SHA.

## 🔗 GitHub API Endpoints Used

| Endpoint | Purpose |
|---|---|
| `GET /repos/{owner}/{repo}/pulls/{pull_number}` | Fetch pull request details |
| `GET /repos/{owner}/{repo}/pulls/{pull_number}/files` | Retrieve changed files |
| `POST /repos/{owner}/{repo}/issues/{pull_number}/comments` | Post scan feedback |
| `POST /repos/{owner}/{repo}/statuses/{sha}` | Submit commit status |

## 🔐 Merge Protection

PR Guardian can integrate with GitHub branch protection rules through its commit status updates.

When the repository administrator configures the submitted status context as a required status check, GitHub can prevent merging when the check fails.

**Note:** This requires the corresponding branch protection configuration in GitHub.

## 🛠️ Getting Started

### Prerequisites

- Node.js and npm
- GitHub account
- GitHub Personal Access Token with appropriate repository permissions

### Installation

```bash
# Clone the repository
git clone <YOUR_REPOSITORY_URL>

# Navigate into the project
cd PR-Guardian

# Install dependencies
npm install

# Start the application
npm start
```

### Environment Configuration

Create a `.env` file in the project root:

```env
GITHUB_TOKEN=your_github_personal_access_token
PORT=3000
```

Keep credentials in environment variables. Never commit your `.env` file to GitHub.

## ⚠️ Current Scope and Limitations

- Uses predefined string-pattern matching rather than format-aware IaC parsing.
- Scans available pull request patches instead of performing a complete repository scan.
- May produce false positives or miss context-dependent misconfigurations.
- GitHub may not provide patches for certain large or binary files.
- Merge enforcement depends on GitHub branch protection configuration.

## 🚀 Future Enhancements

- Integrate format-specific IaC parsers for Terraform, CloudFormation and Bicep.
- Expand security rules using established IaC security policies.
- Introduce automated testing and improved scan coverage.
- Add background workers and job queues for handling concurrent pull requests.
- Improve reporting with severity levels and remediation recommendations.
- Add scan history and security analytics.



*PR Guardian – Catch misconfigurations before they become security incidents.*
<img width="1878" height="685" alt="Screenshot 2026-04-11 122625" src="https://github.com/user-attachments/assets/ca85050c-fd3a-4d4a-8d2e-99743e7d1ca9" />

<img width="1809" height="877" alt="Screenshot 2026-04-11 135833" src="https://github.com/user-attachments/assets/469d4bd6-689a-438f-ab25-a037c4acba05" />
<img width="1021" height="455" alt="Screenshot 2026-05-22 174749" src="https://github.com/user-attachments/assets/897db759-c4e6-4dca-8ded-0ca831945702" />




