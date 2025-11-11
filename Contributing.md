# 🧩 Contributing to 1C:Jet (Turkish Localization)

Thank you for your interest in contributing to **1C:Jet (Türkçe)** — a Turkish localized version of the open-source 1C:Jet learning project.
Your help makes this project better for everyone — whether you fix a small typo, improve translations, or build new features.

---

## 🚀 How to Start

1. **Explore the project on GitHub**
   👉 [https://github.com/1Ci-Company/Jet-TR](https://github.com/1Ci-Company/Jet-TR)

2. **Check the list of open issues**
   Go to the **[Issues](https://github.com/1Ci-Company/Jet-TR/issues)** tab — there you’ll find ideas, bugs, and improvement tasks.
   Each issue has a bilingual description (🇹🇷 + 🇬🇧), so it’s easy to understand the goal.

3. **Pick an issue you’d like to work on**

   * Look for issues labeled `good first issue` if you’re new to 1C:Jet.
   * You can also **propose your own idea** — see below.
   * Comment under the issue with:

     > I’d like to work on this issue 👍

   This helps us coordinate and avoid duplicate work.

---

## 💡 Proposing New Ideas

You’re very welcome to suggest improvements or new features!
To do that:

1. Go to **Issues → New issue**.
2. Choose a clear title and describe your idea in **Turkish and English** (if possible).
3. Add useful details — which part of the app it affects, what the result should be, and how it helps users.

The maintainers will review your suggestion, add labels, and help you get started.

---

## 🧠 Working with Git and 1C:Designer

To start contributing, you’ll use both **GitHub** and **1C:Enterprise Designer**.
Here’s the full workflow:

### 1. Create a branch for your work

1. Fork the repository on GitHub.
   Click **Fork → Create fork**.
2. Clone your fork to your computer:

   ```bash
   git clone https://github.com/<your-username>/Jet-TR.git
   ```
3. Switch to the base community branch:

   ```bash
   git checkout community-tr
   ```
4. Create your feature branch:

   ```bash
   git checkout -b feature/my-new-feature
   ```

---

### 2. Open and configure the project in 1C Designer

To start working with this branch in **1C:Designer**:

1. Create a new 1C infobase

   * Open **1C:Enterprise → Add → Create infobase**
   * You can choose “Create infobase from template” if one exists in your list of templates.
   * However, we recommend creating it **with no configuration** for a clean setup.
2. Open the infobase in **Designer mode** (`Конфигуратор`), then go to
   **Configuration → Open configuration**
3. Load the source code from your working branch:
   **Configuration → Restore configuration from files**

   * Choose **Import from XML files**
   * Select the `cf` folder in your branch’s repository
   * Click **Import**
4. Everything is ready!
   Now update the configuration: **Configuration → Update database configuration**

---

### 3. Implement your feature or fix

Now you can develop your feature in the 1C Designer environment.

📚 **Recommended learning materials**
If you’re new to 1C development, these links are very helpful:

* [Practical Developer Guide 8.3 (in Turkish)](https://kb.1ci.com/1C_Enterprise_Platform/Tutorials/Practical_developer_guide_8.3/?language=tr)
* [Development FAQ and tips (in Turkish)](https://kb.1ci.com/1C_Enterprise_Platform/FAQ/Development/?language=tr)

---

### 4. Test your changes

Run and test your feature to make sure everything works smoothly and doesn’t break existing functionality.

---

### 5. Export your updated configuration to your Git branch

After testing, export the updated configuration back to your branch:

1. In 1C Designer, go to
   **Configuration → Dump configuration to files**
2. Choose **Export to XML files**
3. Specify the path to the `cf` folder inside your local repository branch
4. Click **Export**

Now your changes are saved in the repository and ready for commit.

---

## 🔁 Creating a Pull Request

1. Add and commit your changes:

   ```bash
   git add .
   git commit -m "Added supplier prices report"
   ```
2. Push your branch:

   ```bash
   git push origin feature/my-new-feature
   ```
3. Go to your fork on GitHub and click **“Compare & pull request.”**
4. Write a short, clear description in English or Turkish:

   * What you did
   * Why it’s useful
   * Mention related issue if applicable (e.g., “Fixes #42”)

Then submit your PR — the maintainers will review and merge it.

---

## 🗣️ Communication and Questions

If you have any questions, ideas, or need help:
👉 Join our Telegram community:
**[t.me/jet1ci](https://t.me/jet1ci)**

You can:

* Ask questions about issues
* Get feedback on your work
* Share ideas and get support from other contributors

We’re happy to help!

---

## ✅ Summary

* Create a branch from `community-tr` and load the project in 1C Designer
* Implement and test your feature
* Export your configuration back to files
* Commit and make a Pull Request
* Join the Telegram chat for help and discussion

Every contribution matters — from translation improvements to new features.
Thank you for helping us grow the **1C:Jet (Türkçe)** project 💛
