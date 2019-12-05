Build bin package

```
git clone https://github.com/intel/linux-sgx.git
cd linux-sgx
git checkout sgx_2.5
./download_prebuilt.sh
cd sdk/
make
cd ../
make sdk_install_pkg
```

Upload the built bin file at `./linux/installer/bin/sgx_linux_x64_sdk_2.5.100.49891.bin` to Github release.