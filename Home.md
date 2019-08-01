# Instalando Freeswitch na Raspberry Pi 3 
## RPI 3 com Debian 9 e FS 1.8.X

Como a instalação da maneira mais fácil (via pacotes do Debian) não funcionou, \
foi necessário compilar o código fonte.
Na instalação passei por muitos problemas de falta de dependências e foi um processo tortuoso e demorado de buscas na internet de erros e possíveis soluções, porém entrego aqui já mastigado, um tutorial pronto para copiar e colar.

## Vamos ao passo-a-passo:

apt-get update && apt-get upgrade && apt-get dist-upgrade

wget -O - https://files.freeswitch.org/repo/deb/freeswitch-1.8/fsstretch-archive-keyring.asc | apt-key add -
 
echo "deb http://files.freeswitch.org/repo/deb/freeswitch-1.8/ stretch main" > /etc/apt/sources.list.d/freeswitch.list \
echo "deb-src http://files.freeswitch.org/repo/deb/freeswitch-1.8/ stretch main" >> /etc/apt/sources.list.d/freeswitch.list
 
apt-get update \
apt-get install -y  git build-essential automake autoconf libtool libtool-bin g++ zlib1g-dev  libjpeg-dev libncurses5-dev  libsqlite3-dev  libcurl4-openssl-dev libpcre3-dev libspeex-dev  libspeexdsp-dev libspeex-dev libldns-dev libedit-dev libssl-dev  pkg-config yasm liblua5.3-dev liblua5.3 libopus-dev libsndfile-dev libtool libpq-dev pkg-config libtiff5-dev libtiff5 libvpx-dev libopus-dev uuid-dev libsndfile-dev
  
apt-get build-dep freeswitch
  
cd /usr/src/ \
git clone https://freeswitch.org/stash/scm/fs/freeswitch.git -bv1.8 freeswitch \
cd freeswitch
  
git config pull.rebase true
  
./bootstrap.sh -j

apt-get -y install base-files dbus libdbus-1-3 libpam-systemd libpng-dev libpng-tools libpng16-16 libraspberrypi-bin libraspberrypi-dev libraspberrypi-doc libraspberrypi0 libssh2-1 libssl1.0.2 libsystemd0 libudev1 libwbclient0 openssl raspberrypi-bootloader raspberrypi-kernel raspi-config rsync samba-common systemd systemd-sysv udev unzip xxd
apt-get -y install libjpeg-dev \
apt-get -y install libsqlite3 libsqlite3-dev \
apt-get -y install libspeex-dbg libspeexdsp-dev libspeexdsp1 \
apt-get -y install libtiff-tools libtiff-opengl libtiff5 libtiff5-dev libtiffxx5 pngtools python-libtiff libtiff-doc \
apt-get -y install libspandsp-dev libspandsp-doc libspandsp2

cp /usr/include/lua5.3/*.h src/mod/languages/mod_lua/ \
ln -s /usr/lib/arm-linux-gnueabihf/liblua5.3.so /usr/lib/arm-linux-gnueabihf/liblua.so

git clone https://github.com/yasm/yasm.git && cd yasm && ./autogen.sh && make && make install \
cd .. \
apt-get install libsndfile-dev

cd directory/src \
wget https://cmake.org/files/v3.13/cmake-3.13.3.tar.gz \
tar -zxvf cmake-3.13.3.tar.gz \
cd cmake-3.13.3 \
./bootstrap \
make \
make install

cd directory/src \
git clone https://github.com/signalwire/libks.git \
cd libks \
cmake . \
make \
make install

cd directory/src \
git clone https://github.com/signalwire/signalwire-c.git \
cd signalwire-c \
cmake . \
make \
make install \
cp /usr/local/lib/pkgconfig/*.pc /usr/lib/pkgconfig/ \
cp -f /usr/local/lib/* /usr/lib/


cd /usr/src/freeswitch \
./configure \
make \
make install \
make cd-sounds-install \
make cd-moh-install \
make samples

cd /usr/local \
groupadd freeswitch \
adduser --quiet --system --home /usr/local/freeswitch --gecos "FreeSWITCH open source softswitch" --ingroup freeswitch \ freeswitch --disabled-password \
chown -R freeswitch:freeswitch /usr/local/freeswitch/ \
chmod -R ug=rwX,o= /usr/local/freeswitch/ \
chmod -R u=rwx,g=rx /usr/local/freeswitch/bin/*

ln -s /usr/local/freeswitch/bin/fs_cli /usr/local/bin/fs_cli

nano /etc/rc.local \
/usr/local/freeswitch/bin/freeswitch -u freeswitch -g freeswitch -nonat -ncwait

reboot

fs_cli