## Before making the release:
Make sure the repo is release-ready
* Make sure languages are up-to-date
* Make sure changes have been tested

## Pushing to the server
Navigate to the project directory:
```bash
ssh root@[IP]
cd /mafia-app/updater
```

Redownload the updated repo:
```bash
./auth.sh
```

Kill the previous client process:
```bash
# Check status
systemctl status nginx
# Find the PID of the process using the port (which should be the previous version of the client)
lsof -i :3000
kill PID
```

Restart client & server processes:
```bash
systemctl restart mafia-game-client
systemctl restart mafia-game-server
```

## After the release
* Ask around or check commit history to create a complete change log
* Post the change log in the discord server
* Ideally, get some testing in with real players in case a hot fix is needed.