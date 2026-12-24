# Shinakht — backend workspace snapshot

This repository is a partial backend/Firebase workspace for the Shinakht patient-and-caregiver companion concept. It is **not a complete runnable Flutter application in its current tree**.

## What is present

- `dementia-care/dementiacare-backend/functions/` — Python worker for pairing requests and assistant requests.
- `dementia-care/dementiacare-backend/firebase/firestore.rules` — Firestore security rules and rule tests.
- `dementia-care/dementiacare-backend/functions/requirements.txt` — Python dependencies.
- `dementia-care/app/hello.txt` — placeholder; the Flutter project referenced by older setup instructions is not present in this repository snapshot.

The existing `dementia-care/SETUP.md` refers to an `app/shinakht` Flutter directory and should not be followed until that app is restored or the guide is updated.

## Backend worker

The worker initializes Firebase Admin and polls Firestore for pairing and assistant requests. Configure Firebase Admin credentials and any AI-provider key through the deployment environment; do not commit service-account JSON, `.env` files, or real patient information.

## Security and safety status

- Pairing codes are short-lived, but the worker still needs distributed attempt throttling and stronger abuse monitoring.
- Review Firestore rules against every patient/caregiver operation before deployment.
- Never use real patient data in development or send it to an AI provider.
- The product is not a medical device and must not claim to diagnose or treat.

The worker and rules have not been deployed or integration-tested as part of this documentation/code review.
