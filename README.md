# GitRemainderScript

## Create the script

1. Create the script:

   ```bash
   nano ~/git-reminder.sh
   ```

2. Paste this into the file:

   ```bash
   #!/bin/bash

   while true; do
       sleep 10m
       notify-send "Git Reminder 🚀" "10 minutes passed — git push!"
   done
   ```

3. Save the file:

   - Press `Ctrl+O`
   - Press `Enter`
   - Press `Ctrl+X`

4. Make it executable:

   ```bash
   chmod +x ~/git-reminder.sh
   ```

## Test it

Run:

```bash
~/git-reminder.sh
```

Wait 10 minutes and you should get the popup.

Press `Ctrl+C` to stop it after testing.

## Run it in the background

We do not want the terminal to stay open. Use the same script above and launch it with `nohup` from the shortcut.

## Add the keyboard shortcut

Go to:

- Menu → Preferences → Keyboard → Shortcuts → Custom Shortcuts
- Click **Add custom shortcut**

Set:

- **Name:** Git Reminder
- **Command:** `nohup ~/git-reminder.sh >/dev/null 2>&1 &`
- **Shortcut:** `Ctrl + Alt + G`

## Use it

Now whenever you start coding, press:

```bash
Ctrl + Alt + G
```

The script runs in the background and reminds you to push every 10 minutes.
