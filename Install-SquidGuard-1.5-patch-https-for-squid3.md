### 1. Download dan install BerkeleyDB db-4.8.30.NC
Berkeley DB V.4.8.30 yang merupakan produk Oracle adalah tool pengolah database yang dibutuhkan oleh aplikasi semacam squidGuard.
* Install tool pendukungnya yaitu **bison** dan **flex** : `
```
apt-get install bison flex
```
* Download Berkeley DB V.8.30
```
cd workdir
wget http://download.oracle.com/berkeley-db/db-4.8.30.NC.tar.gz
tar -xzvf db-4.8.30.NC.tar.gz
cd db-4.8.30.NC/build_unix
../dist/configure --prefix=/usr/local/BerkeleyDB
echo "/usr/local/BerkeleyDB/lib" >> /etc/ld.so.conf
ldconfig
cd
```
