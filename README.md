# Extension Security Lists & Analysis

This repository contains categorized lists of browser and IDE extensions along with a detailed security analysis for corporate use. The goal is to identify and mitigate risks associated with third-party extensions, particularly those from high-risk jurisdictions or with intrusive permissions.

## 📂 Repository Structure

- **[Browser Extensions Categorized.csv](Browser%20Extensions%20Categorized.csv)**: A comprehensive list of browser extensions found during the audit, categorized by type and initial risk level.
- **[IDE Extensions Categorized.csv](IDE%20Extensions%20Categorized.csv)**: A list of extensions for various IDEs (VS Code, IntelliJ, etc.), including identification of AI tools and potential dangers.

## 🛡️ Key Security Highlights

### High-Risk Jurisdictions
We pay special attention to extensions developed or supported by entities in:
- **Russia (RU) / Belarus (BY)**: Risk of state influence and data exfiltration to sanctioned regions.
- **China (CN)**: High risk of supply chain attacks and silent updates (the "long con" tactic).
- **Iran (IR)**: Specific tools targeting developers that may contain backdoors.

### Professional Recommendations
- **Principle of Least Privilege**: Block any extension requiring access to all websites (`<all_urls>`) unless strictly necessary.
- **Avoid Consumer AI**: Use only vetted corporate AI solutions to prevent code and IP leakage.
- **Audit Shopping/Coupon Tools**: These tools are often disguised spyware collecting browsing history.
- **Profile Separation**: Always separate work and personal browser profiles to isolate potential threats.

## ⚖️ Usage
This data is intended for IT Security and Compliance teams to build or update corporate extension allowlists/blocklists.