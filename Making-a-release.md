## Before making the release:
- Make sure languages are up-to-date

SSH into the server
```bash
cd /mafia-app/updater
```

## Redownload & Start Server
```bash
./auth.sh
```

## Kill previous client
```bash
# Check status
systemctl status nginx
# Find the process using the port (the previous version of the server)
lsof -i :3000
kill PID
```

## Restart Processes
```bash
systemctl restart mafia-game-client
systemctl restart mafia-game-server
```