This is the Marcus leech build script from GNU Radio

    wget http://www.sbrac.org/files/build-gnuradio && chmod a+x ./build-gnuradio && ./build-gnuradio

If you still have issues with your RTL-SDR device, here below is one of the many ways to install Osmocom drivers and dependencies for the RTL-SDR and other supported SDR devices:

    sudo apt-get install libboost-all-dev libusb-1.0-0-dev python-cheetah doxygen python-docutils cmake

    git clone git://git.osmocom.org/gr-osmosdr
    cd gr-osmosdr/
    mkdir build
    cd build/

then    

    cmake ../

or

    make
    sudo make install
    sudo ldconfig

then

    cd build/
    cmake ../ -DENABLE_DOXYGEN=1
    make -C docs

And here is the URL for the GQRX redundant RTL-SDR driver issues in Ubuntu (and other linux OS)

    http://landoflinux.com/linux_sdr_adsb_gqrx_radio.html