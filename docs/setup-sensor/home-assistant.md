---
title: Install Orb on Home Assistant
shortTitle: Home Assistant
metaDescription: Add network monitoring to your Home Assistant smart home setup with the Orb Home Assistant app.
section: setup-sensor
layout: guides
imageUrl: ../../images/devices/home-assistant.png
subtitle: 'Difficulty: Intermediate 🧑‍🔬'
---

# Install Orb on Home Assistant

## Introduction

This guide will walk you through the process of setting up the Orb sensor as an app in your Home Assistant environment. The Orb Home Assistant app allows you to monitor the network responsiveness and reliability of your Home Assistant instance from anywhere in the world using your mobile device or computer.

With the Orb sensor running in Home Assistant, you can:

- Monitor your Home Assistant's network connectivity and performance
- Track network reliability and responsiveness over time
- Receive push notifications on your Android or iOS device when your Home Assistant instance experiences connectivity issues

## Prerequisites

Before you begin, make sure you have:

- A running Home Assistant instance with the Supervisor (Home Assistant OS, Supervised installation)
- Access to the Home Assistant dashboard
- The Orb app installed on your mobile device or computer (see [Install Orb](/docs/install-orb))
- Administrator access to your Home Assistant instance

## Step 1: Add the Orb Repository to Home Assistant

First, we need to add the Orb repository to your Home Assistant app store:

1. Open your Home Assistant dashboard
2. Navigate to **Settings** > **Apps**

![Home Assistant Apps](../../images/home-assistant/1.2.2.png)

3. Click **Install app** to open the App store
4. Click the menu icon (⋮) in the top-right corner
5. Select **Repositories**

![Select Repositories from menu](../../images/home-assistant/1.4.png)

6. Add the following URL to your repositories:

   ```bash
   https://github.com/orbforge/addon-orb
   ```

![Add repository URL](../../images/home-assistant/1.5.png)

7. Click **Add**

## Step 2: Install the Orb App

Now that you've added the repository, you can install the Orb app:

1. In the App store, type "orb" in the search bar or scroll to find the Orb app

![Find Orb app in store](../../images/home-assistant/2.1.png)

2. Click on the "Orb" app
3. Click the **Install** button

![Install Orb app](../../images/home-assistant/2.3.png)

4. Wait for the installation to complete (this may take a few minutes depending on your internet connection)

## Step 3: Configure and Start the Orb App

After installation, you'll need to configure and start the app:

1. Once installation completes, toggle on **Start on boot** to ensure the app starts automatically when Home Assistant restarts
2. (Optional) Toggle on **Auto update** to keep the app up to date with the latest features and security patches

![Configure Orb app settings](../../images/home-assistant/3.2.png)

3. Click the **Start** button to launch the Orb sensor
4. Wait a moment for the app to initialize

## Step 4: Link Your Orb to Your Account

The final step is to link your new Orb sensor to your account:

1. Open the Orb app on your mobile device or computer
2. Your new Orb sensor should be automatically detected on your local network
3. Follow the in-app prompts to link the sensor to your Orb account
4. Once linked, your Home Assistant Orb will appear in your Orb dashboard

## Troubleshooting

### Orb App Not Appearing in the Store

If you cannot find the Orb app after adding the repository:

- Refresh your browser page
- Verify that you entered the repository URL correctly
- Check if your Home Assistant instance has internet access

### Orb Sensor Not Being Detected by the App

If your Orb sensor is not automatically detected by the app:

- Ensure that your mobile device or computer is on the same network as your Home Assistant instance
- Check that the Orb app is running in Home Assistant
- Restart the Orb app in Home Assistant and try again
- Verify that there are no firewall rules blocking the discovery process

### Connectivity Issues

If your Orb sensor is reporting connectivity issues:

- Check your Home Assistant's internet connection
- Verify that your router is properly configured
- Ensure that your Home Assistant instance has proper DNS settings

For additional help, check the [GitHub repository](https://github.com/orbforge/addon-orb) for the latest updates and known issues.

_Older Home Assistant versions call apps **add-ons**: use **Settings** > **Add-ons** > **Add-on Store** instead._
