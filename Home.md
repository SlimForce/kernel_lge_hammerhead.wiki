fix gcc 4.9
```sh
git checkout origin/lp5.0-caf
git reset --hard b1511515d49bed0497d82ac2c713ff4138c9c8aa
git push origin HEAD:lp5.0-caf
git remote add chaos git@github.com:neobuddy89/hammerhead.git
git fetch chaos
git cp b606c78eef36974dca75b885e5ace28f0492609e
```