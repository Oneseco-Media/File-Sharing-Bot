# File Sharing Bot - Developer Agent Guide

This document is intended for AI agents and human developers who are working on this codebase. It provides an overview of the project structure, technologies used, environment setup, and coding conventions.

## Overview

This repository is a Telegram File-Sharing Bot. It allows users to store documents and posts in a specific Telegram channel (the "Database Channel") and generate special links to access these files. The bot supports multiple files in a single link, customizable welcome and force-subscribe messages, and various admin commands.

## Tech Stack

*   **Language:** Python 3
*   **Telegram Framework:** [Pyrogram](https://github.com/pyrogram/pyrogram) (async implementation) with `pyromod` for conversations/listening.
*   **Web Framework:** `aiohttp` for serving web responses.
*   **Database:** MongoDB (using `pymongo`).

## Directory Structure

*   `bot.py`: The main `Bot` class that extends `pyrogram.Client`. It handles the bot initialization, parsing plugins, starting the web server, and validating the bot's permissions on startup.
*   `main.py`: The entry point script that runs the `Bot`.
*   `config.py`: Environment variable configurations and logging setup.
*   `database/`: Contains `database.py`, which handles MongoDB connections and operations (adding, deleting, checking users).
*   `plugins/`: The core bot logic and command handlers (using Pyrogram plugins).
    *   `start.py`: Handlers for `/start` command, file retrieval logic, and force subscription checks.
    *   `link_generator.py`: Handlers for generating file links (`/batch`, `/genlink`).
    *   `channel_post.py`: Handlers for listening to channel posts and generating links directly.
    *   `route.py`, `web_server.py` (implicitly in plugins via `__init__.py` or `cbb.py`): Logic for the `aiohttp` web server.
    *   `cbb.py`, `useless.py`: Additional callbacks and message handlers.
*   `helper_func.py`: Utility functions, including encoding/decoding IDs for links and checking force subscriptions.

## Environment Variables

To run the bot locally or deploy it, the following key environment variables must be set (configured in `config.py`):

*   `TG_BOT_TOKEN`: The Telegram bot token from @BotFather.
*   `APP_ID`: Telegram API ID from my.telegram.org.
*   `API_HASH`: Telegram API Hash from my.telegram.org.
*   `CHANNEL_ID`: The ID of the database channel where files are stored (e.g., `-100...`).
*   `OWNER_ID`: The Telegram user ID of the bot owner.
*   `DATABASE_URL`: MongoDB URI connection string.
*   `DATABASE_NAME`: The name of the MongoDB database (defaults to `filesharexbot`).
*   `PORT`: Port for the `aiohttp` web server (defaults to `8080`).

Optional variables include `FORCE_SUB_CHANNEL`, `START_MESSAGE`, `FORCE_SUB_MESSAGE`, `CUSTOM_CAPTION`, `PROTECT_CONTENT`, `DISABLE_CHANNEL_BUTTON`, `ADMINS`.

## Coding Conventions & Guidelines

1.  **Asynchronous Programming:** This is a fully asynchronous bot using `asyncio` and Pyrogram's async methods. Ensure all I/O operations (network, database) use `await` appropriately.
2.  **Pyrogram Plugins:** Command handlers and event listeners are organized as Pyrogram plugins inside the `plugins/` directory. When adding new features, try to encapsulate them within appropriate or new plugin files. Use the `@Bot.on_message()` or `@Bot.on_callback_query()` decorators.
3.  **Logging:** Use the logger defined in `config.py` (`from config import LOGGER`). Example: `self.LOGGER(__name__).info("...")`. Avoid using standard `print()` for critical logging.
4.  **Database Operations:** All database interactions should be added to `database/database.py`. The `pymongo` client is currently synchronous, but functions are defined with `async def`. If heavy database usage is expected, consider migrating to `motor` for true asynchronous MongoDB operations, but stick to the current implementation pattern for now.
5.  **Environment Variables:** Do not hardcode secrets or configuration values. Add them to `config.py` using `os.environ.get()` and ensure they have sensible defaults if optional.
6.  **Force Subscription:** The logic for force subscription (checking if a user is in a required channel before using the bot) is an important feature. If you modify message handlers, ensure you respect the force sub checks (usually in `helper_func.py` or `start.py`).
7.  **Content Protection:** The `PROTECT_CONTENT` variable determines if files can be forwarded. Ensure any file sending logic respects this setting when dealing with sensitive documents.

## Running Locally

1.  Clone the repository.
2.  Install dependencies: `pip install -r requirements.txt`.
3.  Set the required environment variables (e.g., in a `.env` file or export them in your shell).
4.  Run the bot: `python main.py`.