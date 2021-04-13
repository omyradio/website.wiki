Server Setup:

 apt install nginx git certbot mc emacs tmux
 snap install youtube-dl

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

```
curl https://download.jitsi.org/jitsi-key.gpg.key | sudo sh -c 'gpg --dearmor > /usr/share/keyrings/jitsi-keyring.gpg'
echo 'deb [signed-by=/usr/share/keyrings/jitsi-keyring.gpg] https://download.jitsi.org stable/' | sudo tee /etc/apt/sources.list.d/jitsi-stable.list > /dev/null

# update all package sources
sudo apt update

```
jitsi-meet icecast2 liquidsoap

 for all domains
  certbot --nginx
 endfor

