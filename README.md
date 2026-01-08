# Team Reminder Service

A small Python backend service that lets teams create users, schedule reminder jobs (e.g., daily standups, deadlines), and send notifications through different channels.

This project is currently used by a small internal team. It started as a simple script and gradually evolved as multiple contributors added new endpoints, data models, and experimental features. As a result, the codebase is functional but shows signs of **organic growth** and potential inconsistencies that can be analyzed from the repository.

## Current High-Level Features

- Create and list users.
- Create and list reminder definitions.
- Trigger sending of simple notifications (synchronous, in-process).
- Very basic health check endpoint.

## For Roadmap Evaluation

When evaluating models, you can provide this repository along with `prompt.txt` or `prompt_chinese.txt` and ask the model to first identify key issues, risks, and opportunities from the code and docs, and then propose a roadmap and milestone structure that addresses those findings while accounting for limited contributors and time.
