Welcome to the AskHer-out wiki!
# 🤝 How to Fork and Contribute to AskHerOut.js

Contributing to open-source projects like **AskHerOut.js** is a rewarding way to collaborate and enhance your skills. Follow this step-by-step guide to fork the repository, make your contributions, and submit them for review.

---

## 1. Fork the Repository

Forking creates a personal copy of the repository under your GitHub account.

- **Navigate to the Repository:**
  - Go to the [[AskHerOut.js repository](https://github.com/mishra9759harshit/askher-crush)](https://github.com/mishra9759harshit/askher-crush).

- **Click the "Fork" Button:**
  - In the top-right corner, click the **Fork** button.
    - ![Fork Button](https://www.gitkraken.com/learn/assets/1-fork-button.png)

---

## 2. Clone Your Fork

Cloning downloads your forked repository to your local machine.

- **Copy the Repository URL:**
  - On your forked repository page, click the **Code** button.
  - Copy the URL provided.
    - ![Clone URL](https://ourcodingclub.github.io/img/02_git/clone.png)

- **Clone the Repository:**
  - Open your terminal or Git Bash.
  - Navigate to the directory where you want to store the project.
  - Run the following command:
    ```bash
    git clone https://github.com/YOUR-USERNAME/askher-crush.git
    ```

---

## 3. Create a New Branch

It's best practice to create a new branch for each feature or fix.

- **Create and Switch to a New Branch:**
  - ```bash
    git checkout -b feature-name
    ```

---

## 4. Make Your Changes

Implement your features or fixes in the codebase.

---

## 5. Commit Your Changes

After making changes, commit them with a descriptive message.

- **Stage and Commit Changes:**
  - ```bash
    git add .
    git commit -m "Add feature-name: Brief description of feature"
    ```

---

## 6. Push Changes to GitHub

Push your changes to your forked repository.

- **Push to Your Branch:**
  - ```bash
    git push origin feature-name
    ```
    - ![Push Changes](https://www.testingdocs.com/wp-content/uploads/2019/02/GitPush.png)

---

## 7. Submit a Pull Request

Propose your changes to the original repository.

- **Navigate to Your Fork on GitHub:**
  - Click the **Compare & pull request** button.
    - ![Pull Request](https://codeyourfuture.github.io/syllabus-master/others/assets/making-a-pull-request/pull-request.png)

- **Create the Pull Request:**
  - Provide a clear title and description of your changes.
  - Click **Create pull request**.

---

## 8. Keep Your Fork Updated

Ensure your fork remains up-to-date with the original repository.

- **Add Upstream Remote:**
  - ```bash
    git remote add upstream https://github.com/mishra9759harshit/askher-crush.git
    ```

- **Fetch and Merge Changes:**
  - ```bash
    git fetch upstream
    git checkout main
    git merge upstream/main
    ```

---

By following these steps, you can effectively contribute to the **AskHerOut.js** project. Happy coding!