# 5. Contribution Guide

The **ISURLOG** firmware is an open-source project, and we welcome contributions from the community! Whether you are providing a simple bug fix, suggesting a new feature, or optimizing power consumption routines, your help is highly valued.

## 5.1 Ways to Contribute

We accept contributions in the following areas:

* **Code Contributions (Pull Requests):** Bug fixes, new sensor drivers, performance optimizations, or new functionalities.
* **Documentation:** Improving the quality, clarity, and completeness of this Wiki or inline comments.
* **Bug Reports:** Submitting clear, detailed reports via the GitHub Issues tracker.
* **Feature Requests:** Suggestions for future functionality or hardware integration.
* **Hardware (Printables):** Providing new or improved accessories, mounts, or enclosures for the datalogger.

## 5.2 Prerequisites for Code Submission

Before submitting a **Pull Request (PR)**, please ensure you meet the following requirements:

1.  **Environment:** You must use the recommended **Ubuntu/WSL** development environment, as detailed in **1. Build Environment Setup**.
2.  **Code Base:** Your development branch must be forked from and up-to-date with the `main` branch of the official **ISURLOG** repository.
3.  **Code Quality:** Adhere to Python/MicroPython coding standards (e.g., PEP 8 where applicable).
4.  **Test Locally:** The code must successfully compile and run without errors on your physical **ISURLOG** device.

## 5.3 The Contribution Process

Follow these steps for a clean and efficient contribution:

### 1. Fork the Repository

Start by forking the main `isurlog-firmware` repository to your personal GitHub account.

### 2. Create a Topic Branch

Create a dedicated branch for your specific fix or feature. This keeps the changes isolated.
```bash
git checkout -b feature/your-awesome-feature

```

### 3. Implement Changes
Commit your changes frequently with descriptive commit messages (e.g., "FIX: Corrected float conversion in PT100 driver").

### 4. Create a Pull Request (PR)
1. Push your topic branch to your personal fork on GitHub.

1. Go to the official ISURLOG repository page and initiate a new Pull Request.

1. PR Description: Clearly describe the problem solved or the feature added. Include details on how you tested the change.

## 5.4 Using the Issues Tracker

Please use the GitHub Issues tab for the following purposes:

* **Bug Reports**: Include clear steps to reproduce the bug, the expected behavior, and the actual behavior observed.

* **Feature Requests**: Describe the new functionality and why it would be valuable to the ISURLOG community.