Server Setup:

 apt install jitsi-meet nginx icecast2 liquidsoap git certbot mc emacs youtube-dl tmux

 tmux

 mkdir /usr/share/liquidsoap/omyradio
 cd /usr/share/liquidsoap/omyradio

 git clone https://github.com/omyradio/radio
 git clone https://github.com/savonet/liquidsoap-daemon

 mkdir audio
 cd audio

 git clone https://github.com/omyradio/jingles

 mkdir lifeindub
 cd lifeindub

 youtube-dl https://feed.podbean.com/lifeindub/feed.xml
 youtube-dl --playlist-random --extract-audio --audio-format mp3 --max-downloads 4 https://www.mixcloud.com/tombauminista/stream/

 mv  /usr/share/jitsi-meet/sounds /usr/share/jitsi-meet/sounds_disabled

 - jitsi logins
 - jitsi css

 for all domains
  certbot --nginx
 endfor

