# Install

     apt-get update  

     curl -sl https://deb.nodesource.com/setup_6.x | sudo -E bash -
     apt-get install nodejs


     apt-get install xvfb
     apt-get install libgtk2.0-0
     apt-get install libxtst6
     apt-get install libxss1
     apt-get install libgconf-2-4
     apt-get install libnss3-dev
     apt-get install libasound2

     git clone xxx
     cd xxx

     npm install


# Start

*Simple inline*
xvfb-run  node_modules/.bin/electron .  

*Using screen*
screen -dmS electron xvfb-run /home/ubuntu/Viewable/node_modules/.bin/electron /home/ubuntu/Viewable


# Crontab

sudo nano /etc/crontab
*/5 * * * * root /home/ubuntu/Viewable/job.sh