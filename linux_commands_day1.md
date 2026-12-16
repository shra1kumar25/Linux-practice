
## File and Directory Management
pwd
ls -lah
mkdir test-folder
touch test.txt
cp test.txt backup.txt
mv backup.txt renamed.txt
cat test.txt
rm renamed.txt

## Searching
find . -name "*.txt"
grep "Linux" linux_commands_day1.md
head -5 linux_commands_day1.md
tail -5 linux_commands_day1.md

## Permissions
chmod 755 deploy.sh
ls -l deploy.sh

## System Monitoring
whoami
uname -a
df -h
du -sh .
ps aux
top

## Process Management
sleep 100 &
jobs
ps aux | grep sleep
