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

