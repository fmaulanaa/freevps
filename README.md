# freevps


open https://github.com/fmaulanaa/freevps
lalu https://remotedesktop.google.com/access
redirect
done


##

jalankan urutan perintah berikut:
##
# 1. Perbaiki kepemilikan direktori runtime (setiap kali container baru dimulai, direktori ini mungkin menjadi milik root)
sudo chown -R $USER:$USER /run/user/$(id -u)
chmod 700 /run/user/$(id -u)

# 2. Pastikan file konfigurasi ada (jika ~/.config sudah hilang, salin dari /etc)
mkdir -p ~/.config/chrome-remote-desktop
MD5=$(echo -n "$(hostname)" | md5sum | cut -d' ' -f1)
if [ ! -f ~/.config/chrome-remote-desktop/host#${MD5}.json ]; then
    sudo cp /etc/chrome-remote-desktop/host.json ~/.config/chrome-remote-desktop/host#${MD5}.json
    sudo chown $USER:$USER ~/.config/chrome-remote-desktop/host#${MD5}.json
    chmod 600 ~/.config/chrome-remote-desktop/host#${MD5}.json
fi

# 3. Jalankan daemon CRD secara manual
export XDG_RUNTIME_DIR=/run/user/$(id -u)
DISPLAY= /opt/google/chrome-remote-desktop/chrome-remote-desktop --start --child-process &

###

ps aux | grep -E 'chrome-remote-desktop|xfce4-session' | grep -v grep
