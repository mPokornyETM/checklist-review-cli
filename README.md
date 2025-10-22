
---

# ✅ Markdown Checklist Code Review CLI

A lightweight CLI tool for automated code reviews based on customizable markdown checklists. Designed to integrate seamlessly into CI/CD pipelines and developer workflows.

---

## 🚀 Features

- Parse and validate markdown-based review checklists
- Enforce checklist completion before merging code
- Supports custom checklist templates per repository or team
- CI/CD integration (Jenkins, GitHub Actions, Azure DevOps, etc.)
- Extensible architecture for plugins (VS Code, Jenkins, Azure DevOps)

---

## 📦 Repositories

This project is split into multiple public repositories under the MIT license:

- `checklist-review-cli` – Core CLI tool
- `checklist-review-vscode` – VS Code extension
- `checklist-review-jenkins` – Jenkins plugin
- `checklist-review-azure` – Azure DevOps plugin *(planned)*

---

## 🛠️ Installation

```bash
npm install -g checklist-review-cli
# or
cargo install checklist-review-cli
```

*(Adjust based on your implementation language)*

---

## 📋 Usage

```bash
checklist-review validate path/to/checklist.md
```

### Example

```bash
checklist-review validate .github/review-checklist.md
```

Returns a summary of completed and missing items, and exits with non-zero code if validation fails.

---

## 🔧 Configuration

You can define custom checklist paths and rules in a `.checklist-review.yml` file:

```yaml
checklist:
  path: .github/review-checklist.md
  required: true
```

---

## 🧪 CI/CD Integration

Add the CLI to your pipeline to enforce checklist validation before merging:

### GitHub Actions

```yaml
- name: Validate Code Review Checklist
  run: checklist-review validate .github/review-checklist.md
```

### Jenkins

Use the Jenkins plugin to integrate directly.

---

## 📄 License

MIT License. See LICENSE for details.

---

## 🤝 Contributing

We welcome contributions! Please see CONTRIBUTING.md for guidelines.

---

## 📬 Contact

Maintained by Martin Pokorný. For issues, please use the GitHub issue tracker.

---

Would you like me to generate a version with badges, or tailor it for a specific language like Rust, Node.js, or Python?
