# FedID identity-verification concept

A privacy-focused identity-verification interface prototype. This repository currently contains a Streamlit wrapper and a bundled standalone HTML experience; it does not contain the React, Node, Solidity, or production ZKP system described in earlier documentation.

## Architecture

```text
Streamlit entry point (streamlit_app.py)
        |
Embedded standalone HTML interface (standalone.html)
        |
Optional bundling step (bundle_standalone.py)
```

`EMAILJS_SETUP.md` documents the optional contact-form integration. `vercel.json` contains deployment configuration.

## Run locally

```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
```

## Scope and limitations

Treat this as a UI/demo concept, not a verified identity service. Do not submit real identity documents or personal information. The current repository does not implement production-grade identity proofing or cryptographic zero-knowledge verification.
