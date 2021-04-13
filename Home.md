Server Setup:

 apt install jitsi-meet nginx icecast2 liquidsoap git

 mkdir /usr/share/liquidsoap/omyradio
 cd /usr/share/liquidsoap/omyradio

 git clone https://github.com/omyradio/radio

 mkdir audio
 cd audio
 
 git clone https://github.com/omyradio/jingles

 mv  /usr/share/jitsi-meet/sounds /usr/share/jitsi-meet/sounds_disabled
