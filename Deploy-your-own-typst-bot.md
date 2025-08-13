# Deploy your own typst Bot

This guide will walk you through the steps to deploy your own instance of the Typst rendering Discord bot on the virtual machine of your choice. This is perfect for users who want to host a private bot for their own communities with full control over the service.

-----

## Prerequisites

Before you begin, ensure you have the following ready:

1.  **A Virtual Machine (VM):** Any Linux VM will work. This guide assumes you have SSH access to your VM.
2.  **Docker & Docker Compose:** You must have Docker and Docker Compose installed on your VM.
3.  **A Discord Application (Bot):** You need to create a new bot on the [Discord Developer Portal](https://www.google.com/search?q=https://discord.com/developers/applications).
    * Make sure to enable the **Message Content Intent** under the "Bot" tab.
    * Copy the bot's token; you will need it in the next steps.

-----

## Step-by-Step Deployment Guide

Follow these steps from your VM's terminal.

### Step 1: Clone the Repository

First, clone the `typst-bot` repository from GitHub to your VM.

```bash
git clone https://github.com/mattfbacon/typst-bot.git
cd typst-bot
```

### Step 2: Configure Your Bot Token

You need to provide your `DISCORD_TOKEN` to the bot. This must be done by creating a file named `.env` in the root of the `typst-bot` repository.

1.  From the `typst-bot` directory, use the `cat` command to create the file securely.

    ```bash
    cat > .env
    ```

2.  After running the command, your terminal will be ready for input. Type the following line and press **Enter**:

    ```
    DISCORD_TOKEN="YOUR_DISCORD_BOT_TOKEN"
    ```

    **Important:** Replace `YOUR_DISCORD_BOT_TOKEN` with the actual token you copied from the Discord Developer Portal.

3.  After the line, press **Ctrl + D** to save the file and exit the input mode.

This method ensures your token is never stored in your command history.

### Step 3: Set Secure Permissions for the Token

For security, ensure that your `.env` file is only readable by you.

```bash
chmod 600 .env
```

### Step 4: Run the Bot with Docker Compose

Finally, run the bot using `docker compose` in detached mode.

```bash
docker compose up -d
```

The `-d` flag runs the bot in the background, freeing up your terminal.

-----

## What Happens Next?

  * Docker will automatically pull the necessary images and start the bot service.
  * Your bot will connect to Discord and listen for messages in any server it has been invited to.
  * You can check the status of your bot at any time by running `docker compose ps` from within the repository directory.
  * To view the logs, use `docker compose logs`.
  * To stop the bot, use `docker compose down`.

Enjoy your self-hosted Typst bot!

